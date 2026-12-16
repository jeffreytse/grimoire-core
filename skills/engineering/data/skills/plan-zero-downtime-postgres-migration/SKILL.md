---
name: plan-zero-downtime-postgres-migration
description: Use when changing the schema of a busy production PostgreSQL table — adding constraints, foreign keys, NOT NULL, or indexes, changing a column type, dropping or renaming columns, or backfilling data — where an ordinary ALTER TABLE could queue behind long transactions and stall all traffic.
source: PostgreSQL Global Development Group, PostgreSQL 17/18 Documentation (Explicit Locking — table-level lock modes, ALTER TABLE NOT VALID / VALIDATE CONSTRAINT, CREATE INDEX CONCURRENTLY, lock_timeout); GitLab Development Docs "Avoiding downtime in migrations"; Braintree/PayPal "Safe Operations For High Volume PostgreSQL"; postgres-ai/postgresai postgres-migrations (Apache-2.0)
tags: [postgresql, zero-downtime, schema-migration, locking, backfill, expand-contract]
related: [write-database-migration, design-postgres-schema, validate-postgres-changes-at-production-scale, design-postgres-indexes, plan-embedding-model-migration]
---

# Plan Zero-Downtime Postgres Migration

Sequence every DDL step so it either takes only a brief lock guarded by `lock_timeout` and retries, or runs online (`CONCURRENTLY`, `NOT VALID` then `VALIDATE`), and spread breaking changes across releases with expand-contract.

## Why This Is Best Practice

**Adopted by:** GitLab's database migration guidelines, Braintree's "Safe Operations for High Volume PostgreSQL", and migration linters such as `strong_migrations` (Rails) and `squawk` encode the same rules; the PostgreSQL manual documents the lock level each `ALTER TABLE` form takes.
**Impact:** Even a metadata-only `ALTER TABLE` needs an `ACCESS EXCLUSIVE` lock. If it waits behind one long-running query, every new query on that table queues behind it — a sub-millisecond change becomes a full outage. `lock_timeout` + retry bounds that blast radius.
**Why best:** Maintenance windows don't scale for continuously deployed services, and "it was fast in staging" ignores lock queues and production data volume. Online patterns let the change land during normal traffic.

Sources: PostgreSQL Documentation §13.3 "Explicit Locking", ALTER TABLE, CREATE INDEX; GitLab Docs "Avoiding downtime in migrations"; Braintree Engineering (2014); postgres-ai/postgresai

## Steps

### 1. Classify each statement's lock and work

For each DDL step note the lock level and whether it scans or rewrites the table. Examples: `ADD COLUMN` with no default or a constant default (PG 11+) is metadata-only; `ALTER COLUMN TYPE` usually rewrites; `SET NOT NULL` scans under `ACCESS EXCLUSIVE`; `ADD FOREIGN KEY` scans both tables unless `NOT VALID`.

### 2. Guard every locking statement

```sql
SET lock_timeout = '2s';
ALTER TABLE orders ADD COLUMN note text;
```
Wrap in a client-side retry loop with backoff (each attempt a fresh transaction). Never retry inside an outer transaction or a PL/pgSQL `EXCEPTION` block — that keeps earlier locks held.

### 3. Replace scanning operations with online forms

| Goal | Online pattern |
|---|---|
| Index | `CREATE INDEX CONCURRENTLY` (outside a transaction) |
| Foreign key | `ADD CONSTRAINT ... NOT VALID`, then `VALIDATE CONSTRAINT` |
| CHECK / length limit | `ADD CONSTRAINT ... CHECK (...) NOT VALID`, then `VALIDATE` |
| NOT NULL (PG 12–17) | `CHECK (col IS NOT NULL) NOT VALID` → `VALIDATE` → `SET NOT NULL` (uses the check) → drop check |
| Type change | Expand-contract: new column, dual-write, backfill, switch reads, drop old |

`VALIDATE CONSTRAINT` takes a weaker lock that allows reads and writes.

### 4. Index the child before adding a foreign key

Create the FK column's index concurrently first, then add the FK `NOT VALID`, then validate.

### 5. Backfill in small batches

Update by primary-key range in batches sized to finish in well under a second, commit each batch, and throttle on replication lag and vacuum. Never one giant `UPDATE` (long transaction, bloat, lag) and never `OFFSET` paging. Finish with a sweep for rows written during the backfill.

### 6. Refresh statistics before new queries ship

After adding a column that new code will filter, join, or sort on, run `ANALYZE table` before deploying that code — otherwise the planner uses default guesses and may pick sequential scans.

### 7. Spread destructive changes across releases

Drop or rename: (1) stop reading/writing the column in code and ignore it in the ORM, (2) deploy, (3) drop the column in a later release. Never `DROP ... CASCADE` on production objects.

### 8. Rehearse and watch

Run the full sequence on a production-sized clone; during rollout watch `pg_stat_activity` for lock waits and be ready to cancel the DDL session (`pg_cancel_backend`) if it blocks traffic.

## Rules

- Every `ALTER`/`DROP` on a live table runs with a short `lock_timeout` and retries.
- Indexes are created and dropped `CONCURRENTLY`.
- Constraints are added `NOT VALID`, then validated separately.
- No table rewrite on a large live table — use expand-contract.
- Backfills are batched and throttled; `ANALYZE` before dependent queries deploy.
- Column drops and renames span at least two deploys.

## Examples

**Adding a required FK on a 400M-row table.** (1) `CREATE INDEX CONCURRENTLY line_items_order_id_idx`; (2) with `lock_timeout = '2s'` and retries: `ALTER TABLE line_items ADD CONSTRAINT line_items_order_id_fkey FOREIGN KEY (order_id) REFERENCES orders NOT VALID`; (3) `ALTER TABLE line_items VALIDATE CONSTRAINT line_items_order_id_fkey` during normal traffic.

**int4 → bigint key.** Add `id_new bigint`, trigger to dual-write, batched backfill, build unique index concurrently, then a short guarded swap transaction that renames columns and attaches the primary key using the prebuilt index.

## Common Mistakes

- **No `lock_timeout`** — DDL waits behind a report query and freezes the table.
- **`CREATE INDEX CONCURRENTLY` inside a migration transaction** — it errors; many frameworks wrap migrations in transactions by default.
- **Leaving an `INVALID` index** after a failed concurrent build.
- **Single-statement backfill** of millions of rows.
- **Renaming a column in one deploy** while old app instances still use the old name.

## When NOT to Use

- New tables with no traffic — create them directly (see `design-postgres-schema`).
- General migration-file hygiene (naming, up/down, never editing merged migrations) — see `write-database-migration`.
- Small tables in low-traffic systems where a brief lock is acceptable and verified.
