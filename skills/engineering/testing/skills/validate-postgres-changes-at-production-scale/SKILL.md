---
name: validate-postgres-changes-at-production-scale
description: Use when a PostgreSQL migration, new index, or SQL rewrite passed CI but must be proven safe before production — verifying lock behavior, query plans, and performance on realistic data volume and statistics instead of tiny fixtures, or when a change that looked fine in staging regressed in production.
source: PostgreSQL Global Development Group, PostgreSQL 17/18 Documentation (Using EXPLAIN, Statistics Used by the Planner, pg_locks, pgbench, pg_stat_statements); Brendan Gregg, "Systems Performance" 2nd ed. (2020) — active benchmarking; postgres-ai/postgresai postgres-testing (Apache-2.0)
tags: [postgresql, database-testing, query-plans, migration-testing, benchmarking, thin-clones]
related: [plan-zero-downtime-postgres-migration, optimize-postgres-slow-query, apply-benchmark-rigor, run-load-test, write-integration-test]
---

# Validate Postgres Changes at Production Scale

Prove a schema or query change on a copy that matches production's size, skew, and planner settings — checking locks, plans across each migration state, and cold-versus-warm performance — because PostgreSQL plans on small fixtures do not predict production plans.

## Why This Is Best Practice

**Adopted by:** Database-branching and thin-clone tooling (Database Lab Engine, Neon branches, Aurora fast clones, ZFS/LVM snapshots) exists precisely so teams can test migrations on full-size copies; the PostgreSQL manual warns that `EXPLAIN` results on small test tables do not extrapolate to large tables.
**Impact:** The planner chooses plans from table size and statistics. A sequential scan is correct on a 200-row CI fixture and catastrophic on 200M rows; a migration that is instant on an empty table can hold `ACCESS EXCLUSIVE` for minutes on a large one.
**Why best:** Unit and integration tests verify correctness, not plan choice or lock duration. Testing in production is too late. A production-shaped clone is the only place both are observable safely.

Sources: PostgreSQL Documentation §14.1 "Using EXPLAIN" (caveats), §14.2, §13.3; Gregg, *Systems Performance* (2020); postgres-ai/postgresai

## Steps

### 1. Get a representative environment

Prefer a restore or copy-on-write clone of production (masked if required). If that's impossible, load synthetic data at production row counts **and** distribution skew, then copy non-default planner settings (`random_page_cost`, `effective_cache_size`, `work_mem`, `default_statistics_target`) from production.

### 2. Prove the lock footprint of each DDL step

In one session run the DDL inside a transaction; in another, inspect `pg_locks` for its lock modes. Time the statement. Run a canary loop of representative queries during the migration and record the maximum delay. A step that takes `ACCESS EXCLUSIVE` and also scans or rewrites the table must be redesigned (see `plan-zero-downtime-postgres-migration`). Confirm no `INVALID` indexes remain afterwards.

### 3. Test plans across every migration state

New queried columns pass through states the final schema hides. Capture `EXPLAIN (ANALYZE, BUFFERS)` for the new queries at:
1. right after DDL, before `ANALYZE` (missing statistics);
2. after `ANALYZE` when the column is all `NULL`/default;
3. after partial backfill + `ANALYZE`;
4. after full backfill + `ANALYZE`.
Deploy new query code only at a state whose plan is acceptable.

### 4. Measure cold and warm separately

Run once cold (on a disposable host, after restarting Postgres and dropping OS cache — name every cache layer flushed), then 2–3 warm runs. Compare buffers (`shared hit + read`), temp I/O, and latency. Never flush caches or reset stats on a shared host.

### 5. Benchmark one variable at a time

Use `pgbench` with a custom script or replayed queries; fix client count, duration, and data snapshot; change one thing; check the error count is zero (failed transactions inflate TPS).

### 6. Diff the workload, not only the target query

Snapshot `pg_stat_statements` and `pg_stat_user_tables` before and after a replayed workload. Look for regressions elsewhere: increased `wal_bytes`, lost HOT updates (`n_tup_hot_upd`), new temp spills.

### 7. Record evidence with the change

Attach plans, lock observations, and timings to the PR so reviewers see proof, not assertions.

## Rules

- Never claim a plan is safe from a fixture of a few hundred rows.
- Run `EXPLAIN ANALYZE` on writes only on an isolated copy.
- Test the missing-statistics state, not only the final state.
- Separate cold and warm measurements and state which caches were flushed.
- One variable per benchmark run; zero hidden errors.
- Destructive cache flushes and stat resets only on dedicated test hosts.

## Examples

**Missing-stats regression caught.** Adding `archived_at` plus a query `WHERE archived_at IS NULL OR owner_id = $1 LIMIT 1` looked fine after backfill, but in state 1 (no stats) the clone showed a 90-second sequential scan. Fix: run `ANALYZE` in the migration and ship the query one release later.

**Lock proof.** A proposed `ALTER COLUMN TYPE varchar(100) → text` was proven metadata-only on the clone (no `relfilenode` change, sub-millisecond), while `varchar(100) → varchar(50)` would rewrite — the team switched to `text` + `CHECK ... NOT VALID`.

## Common Mistakes

- **Trusting CI plans** — tiny tables always seq-scan or always index-scan regardless of production behavior.
- **Only testing the end state** of a multi-step migration.
- **Benchmarking warm cache only** — hides I/O cost seen after failover or restart.
- **Changing several settings per run** — can't attribute the result.
- **Running cache flushes on a shared staging DB** — disrupts other teams and skews their results.

## When NOT to Use

- Purely additive changes on small, low-traffic tables where lock and plan risk is negligible.
- Correctness testing of application logic — use `write-integration-test`.
- Diagnosing an already-slow production query — start with `optimize-postgres-slow-query`.
