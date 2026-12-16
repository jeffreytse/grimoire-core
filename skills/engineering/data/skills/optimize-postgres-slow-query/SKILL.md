---
name: optimize-postgres-slow-query
description: Use when PostgreSQL CPU, I/O, or latency is high and you need to find which queries matter and fix them — reading EXPLAIN (ANALYZE, BUFFERS) output, ranking pg_stat_statements, or rewriting deep OFFSET pagination, N+1 loops, OR-plus-LIMIT queries, temp-file spills, or plans with bad row estimates.
source: PostgreSQL Global Development Group, PostgreSQL 17/18 Documentation (Using EXPLAIN, pg_stat_statements, Planner Statistics, CREATE STATISTICS, Resource Consumption — work_mem); Markus Winand, "We need tool support for keyset pagination" (use-the-index-luke.com); postgres-ai/postgresai postgres-query-tuning (Apache-2.0)
tags: [postgresql, query-optimization, explain-analyze, pg-stat-statements, keyset-pagination, performance-tuning]
related: [design-postgres-indexes, write-sql-query, validate-postgres-changes-at-production-scale, audit-performance, apply-benchmark-rigor]
---

# Optimize Postgres Slow Query

Rank queries by total workload impact first, then fix each one from `EXPLAIN (ANALYZE, BUFFERS)` evidence — buffers and row-estimate errors, not milliseconds alone — with targeted indexes, statistics, or SQL rewrites.

## Why This Is Best Practice

**Adopted by:** The PostgreSQL manual's "Using EXPLAIN" chapter and `pg_stat_statements` extension are the canonical tuning tools; managed Postgres services (Amazon RDS Performance Insights, Google Cloud SQL Query Insights, Azure) build their query dashboards on the same normalized-statement statistics.
**Impact:** Workload is usually concentrated: a handful of normalized statements account for most total execution time, so ranking by `total_exec_time` aims effort where it matters. Buffer counts reveal I/O work that timing alone hides — a query that is fast only because its pages were cached will be slow on a cold replica.
**Why best:** Tuning the query a user complained about, or the one with the highest single-call latency, often misses the cheap query called a million times. Guessing at indexes without reading the plan adds write cost without fixing the real node.

Sources: PostgreSQL Documentation §14.1 "Using EXPLAIN", F.30 "pg_stat_statements", §14.2 "Statistics Used by the Planner"; Winand, use-the-index-luke.com; postgres-ai/postgresai

## Steps

### 1. Rank the workload

Query `pg_stat_statements` ordered by `total_exec_time` (also look at `shared_blks_read`, `temp_blks_written`, `wal_bytes`). Pick the top statements by share of total time, and note calls and mean time — high-call cheap queries are often N+1 patterns.

### 2. Capture a trustworthy plan

- On production, use plain `EXPLAIN` (no execution) for writes and volatile statements; `EXPLAIN ANALYZE` actually runs the statement.
- Run `EXPLAIN (ANALYZE, BUFFERS, SETTINGS)` on a production-sized clone, or on production only for read-only queries with a `statement_timeout`.
- Use real parameter values, including skewed ones.

### 3. Read the plan for the real cost

For each node compare **estimated vs actual rows** (off by 10x+ means a statistics problem), **buffers** (`shared hit + read` = pages touched), **Rows Removed by Filter** (index doesn't match the predicate), **Heap Fetches** (index-only scan defeated), **temp read/written** or `Sort Method: external merge` (spill), and loops on nested-loop inner sides.

### 4. Fix estimates before forcing plans

- Stale stats: `ANALYZE table`.
- Correlated columns (`city`, `zip`): `CREATE STATISTICS ... (dependencies, ndistinct, mcv)` then `ANALYZE`.
- Skewed column: raise `ALTER TABLE ... ALTER COLUMN ... SET STATISTICS`.
- New column or expression index never analyzed: run `ANALYZE` — missing stats fall back to default selectivity guesses.

### 5. Apply the matching rewrite

| Symptom | Fix |
|---|---|
| `OFFSET 100000 LIMIT 20` | Keyset: `WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT 20` |
| Same query called once per row (N+1) | One query with `= ANY($1::bigint[])` or a join |
| `a = $1 OR b = $2` with `LIMIT` doing a Seq Scan | `UNION ALL` of two indexed top-N queries, then outer `LIMIT` |
| Sort/hash spills to temp | Raise `work_mem` for that session/role only, or add an index providing order |
| Filter after index scan removes most rows | Index on the filtering columns (see `design-postgres-indexes`) |
| No-op `ON CONFLICT DO UPDATE` to fetch existing rows | Select first, insert only when missing |

### 6. Verify the fix the same way

Re-run the same `EXPLAIN (ANALYZE, BUFFERS)` and compare buffers and rows, not only time; then compare `pg_stat_statements` deltas after deploy.

## Rules

- Rank by total time before tuning any single query.
- Never `EXPLAIN ANALYZE` a mutating statement on production.
- Judge plans by buffers and estimate accuracy, not milliseconds alone.
- Fix statistics before adding hints or planner overrides.
- Keep global `work_mem` conservative; raise it per session or role for measured spills.
- Replace deep `OFFSET` with keyset pagination on a unique, non-null sort key.

## Examples

**Admin list page.** p95 900 ms; plan showed `Limit -> Sort (external merge) -> Seq Scan` with `OFFSET 50000`. Rewrote to keyset on `(created_at, id)` with a matching index: buffers dropped from ~180k to ~40 and p95 to 3 ms.

**Bad estimate.** `WHERE country = 'DE' AND city = 'Berlin'` estimated 12 rows, actual 48,000, so the planner chose a nested loop. `CREATE STATISTICS addr_dep (dependencies) ON country, city FROM addresses; ANALYZE addresses;` — planner switched to a hash join.

## Common Mistakes

- **Tuning from timing only** — warm-cache runs hide I/O; compare buffers.
- **`EXPLAIN ANALYZE DELETE ...` on production** — it deletes the rows.
- **Raising global `work_mem`** — multiplied by every sort/hash node and connection, it risks OOM.
- **Adding an index per slow query** without checking existing composites or write cost.
- **Testing on a 100-row dev table** — the planner picks different plans at production scale.

## When NOT to Use

- Designing indexes for a new table up front — use `design-postgres-indexes`.
- Lock waits or blocked DDL rather than slow execution — see `plan-zero-downtime-postgres-migration`.
- System-wide issues (bloat, vacuum lag, connection exhaustion) — use `diagnose-postgres-vacuum-and-bloat`.
- Engine-agnostic SQL authoring — use `write-sql-query`.
