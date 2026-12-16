---
name: diagnose-postgres-vacuum-and-bloat
description: Use when a PostgreSQL table or index keeps growing after deletes or updates, dead tuples pile up, autovacuum seems to never finish or can't remove rows, transaction ID wraparound warnings appear, or someone proposes VACUUM FULL or disabling autovacuum to fix it.
source: PostgreSQL Global Development Group, PostgreSQL 17/18 Documentation §24.1 "Routine Vacuuming" (Preventing Transaction ID Wraparound, The Autovacuum Daemon), pg_stat_activity, pg_replication_slots, pg_prepared_xacts; pg_repack project documentation; postgres-ai/postgresai postgres-operations (Apache-2.0)
tags: [postgresql, vacuum, autovacuum, table-bloat, xid-wraparound, database-operations]
related: [configure-postgres-production-guardrails, optimize-postgres-slow-query, design-postgres-indexes, write-sre-runbook, design-application-observability]
---

# Diagnose Postgres Vacuum and Bloat

Find what is preventing vacuum from removing dead tuples — almost always an old `xmin` horizon held by a session, slot, prepared transaction, or standby — fix that blocker, then tune autovacuum per table and remove existing bloat online.

## Why This Is Best Practice

**Adopted by:** The PostgreSQL manual's "Routine Vacuuming" chapter defines the mechanism; incident reports from operators of large Postgres fleets repeatedly trace wraparound emergencies and runaway bloat to long-open transactions, abandoned replication slots, and forgotten prepared transactions rather than to autovacuum settings.
**Impact:** Vacuum cannot remove any row version still visible to the oldest open snapshot. One `idle in transaction` session left open for a day makes every update-heavy table grow for a day, slows index scans, and pushes the cluster toward XID wraparound, where PostgreSQL eventually refuses new transactions to protect data.
**Why best:** Common reflexes make things worse: `VACUUM FULL` takes an `ACCESS EXCLUSIVE` lock and rewrites the table; disabling autovacuum defers work until an unstoppable anti-wraparound vacuum; tuning autovacuum harder does nothing while the horizon is pinned.

Sources: PostgreSQL Documentation §24.1, §28.2 (Statistics views), §27 (Replication slots); pg_repack docs; postgres-ai/postgresai

## Steps

### 1. Confirm the symptom

From `pg_stat_user_tables`: `n_dead_tup`, `last_autovacuum`, `autovacuum_count`. Compare table/index size trends. Check `age(datfrozenxid)` in `pg_database` and `age(relfrozenxid)` per table for wraparound risk.

### 2. Check all xmin horizon blockers

Find the oldest of:
- **Sessions:** `pg_stat_activity` ordered by `age(backend_xmin)` and `xact_start`; look for `idle in transaction`.
- **Replication slots:** `pg_replication_slots` — `xmin`, `catalog_xmin`, inactive slots.
- **Prepared transactions:** `pg_prepared_xacts` — forgotten two-phase commits.
- **Standbys with `hot_standby_feedback = on`** — their long queries hold the primary's horizon (`pg_stat_replication.backend_xmin`).
`VACUUM (VERBOSE)` output reports "dead row versions cannot be removed yet" and the oldest xmin.

### 3. Remove the blocker safely

Cancel before terminating: `pg_cancel_backend(pid)`, then `pg_terminate_backend(pid)` if needed. Drop abandoned slots only after confirming the consumer is gone; `ROLLBACK PREPARED` orphaned 2PC transactions after confirming with the owning app. Then run ordinary `VACUUM (VERBOSE)` on the worst tables.

### 4. Tune autovacuum per table, not globally off

For large, update-heavy tables lower `autovacuum_vacuum_scale_factor` (or set it near zero and use `autovacuum_vacuum_threshold` so vacuum triggers on a fixed dead-row count rather than a percentage of a huge table) and raise cost limits so vacuum keeps pace; for insert-only tables rely on insert-triggered vacuum (PG 13+) for visibility-map and freezing. Make sure `autovacuum_max_workers` and `maintenance_work_mem` are adequate.

### 5. Remove existing bloat online

Vacuum makes space reusable but rarely shrinks files. To reclaim it on live systems use `REINDEX CONCURRENTLY` for indexes and `pg_repack`/`pg_squeeze` (or `REPACK CONCURRENTLY` where available) for tables. Ensure free disk for a full copy.

### 6. Prevent recurrence

Set `idle_in_transaction_session_timeout`, `statement_timeout` (and `transaction_timeout` on PG 17+) for app roles; cap slot retention with `max_slot_wal_keep_size`; alert on oldest-xmin age, dead-tuple ratio, and `datfrozenxid` age (see `configure-postgres-production-guardrails`).

## Rules

- Find the horizon blocker before tuning anything.
- Check all four blocker types: sessions, slots, prepared transactions, standby feedback.
- Cancel before terminate.
- Never disable autovacuum globally; tune per table.
- No `VACUUM FULL` on live production tables; use online repack.
- During a wraparound emergency, clear the blocker and run plain `VACUUM`, not `VACUUM FULL` or aggressive `FREEZE` on everything.

## Examples

**Runaway `jobs` table.** 3 GB grew to 80 GB in a week despite autovacuum running constantly. `VACUUM VERBOSE` reported dead rows not yet removable; `pg_replication_slots` showed an inactive logical slot from a decommissioned CDC connector holding `catalog_xmin`. Dropping the slot let vacuum clean up; `pg_repack` reclaimed disk; an alert on inactive slots was added.

**Wraparound warning.** Logs warned the database must be vacuumed within N transactions. Oldest blocker: a BI session `idle in transaction` for 9 days. Terminated it, ran `VACUUM (VERBOSE)` on the oldest-`relfrozenxid` tables first, and set `idle_in_transaction_session_timeout` for the BI role.

## Common Mistakes

- **Raising autovacuum aggressiveness while a slot pins xmin** — burns I/O, removes nothing.
- **`VACUUM FULL` at peak** — blocks all access for the rewrite duration.
- **Ignoring standby feedback** — long analytics queries on a replica bloat the primary.
- **Treating index bloat with table repack only** — indexes may need `REINDEX CONCURRENTLY` separately.
- **Assuming vacuum returns disk to the OS** — it generally doesn't.

## When NOT to Use

- Slow individual queries with healthy dead-tuple counts — use `optimize-postgres-slow-query`.
- Disk growth from WAL rather than tables (archiving failures, slot retention) — investigate WAL and slots directly.
- Non-PostgreSQL MVCC engines; mechanisms differ.
