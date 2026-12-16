---
name: design-postgres-schema
description: Use when creating new PostgreSQL tables or reviewing a proposed Postgres DDL — choosing primary key types, timestamp and money types, text length limits, foreign-key indexes, partitioning, JSONB versus columns, or Row-Level Security policies — before the schema ships and becomes expensive to change.
source: PostgreSQL Global Development Group, PostgreSQL 17/18 Documentation (Data Types, Constraints, Table Partitioning, Row Security Policies, Routine Vacuuming); PostgreSQL Wiki "Don't Do This"; postgres-ai/postgresai postgres-schema-design (Apache-2.0)
tags: [postgresql, schema-design, data-types, primary-keys, partitioning, row-level-security, ddl]
related: [design-data-model, design-postgres-indexes, plan-zero-downtime-postgres-migration, write-database-migration, write-sql-query]
---

# Design Postgres Schema

Choose PostgreSQL-specific keys, types, constraints, and partitioning so that the schema stays correct, compact, and cheap to evolve for years instead of forcing a live-table rewrite later.

## Why This Is Best Practice

**Adopted by:** The PostgreSQL project's own "Don't Do This" wiki page codifies most of these rules (no `timestamp` for instants, no `money`, no `char(n)`, no `varchar(n)` by default, no `SERIAL` for new work); identity columns are the SQL-standard replacement for `SERIAL` since PostgreSQL 10, and `uuidv7()` is built in from PostgreSQL 18.
**Impact:** Key and type mistakes are the costliest to fix later — an `int4` primary key that overflows, or a `timestamp` column that silently stored local time, requires a full-table rewrite or a multi-release type swap on a live system. Missing indexes on referencing foreign-key columns turn every parent `DELETE` into a sequential scan of the child.
**Why best:** Generic data-modeling advice (normalize, add constraints) is necessary but not sufficient; PostgreSQL has engine-specific behaviors — no automatic FK indexes, MVCC tuple overhead, alignment padding, TOAST, RLS evaluated per row — that only a Postgres-aware review catches.

Sources: PostgreSQL Documentation §8 (Data Types), §5.4 (Constraints), §5.11 (Table Partitioning), §5.9 (Row Security Policies); PostgreSQL Wiki "Don't Do This"; postgres-ai/postgresai

## Steps

### 1. Pick primary keys that will never overflow or fragment

- Default: `id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY`.
- Need globally unique or client-generated IDs: use time-ordered UUIDv7 (`uuidv7()` on PG 18+, or an app-side generator). Random UUIDv4 keys scatter inserts across the B-tree, inflating WAL and cache misses on hot tables.
- Avoid `int4`/`serial` on any table that can grow; the int4 → int8 swap later is a multi-step live migration.

### 2. Choose types by meaning, not habit

| Data | Use | Avoid |
|---|---|---|
| A moment in time | `timestamptz` | `timestamp` (no zone) |
| Wall-clock schedule ("9:00 local") | `timestamp` + IANA zone column | `timestamptz` alone |
| Money | `numeric(p,s)` or `bigint` minor units | `money`, `real`, `double precision` |
| Bounded text | `text` + `CHECK (char_length(col) <= N)` | `varchar(N)`, `char(N)` |
| Small closed set | `text` + `CHECK (col IN (...))` or lookup table | enum when values change often |

`text` + `CHECK` lets you change the limit with `NOT VALID` + `VALIDATE` instead of a type change.

### 3. Index referencing foreign-key columns deliberately

PostgreSQL indexes the referenced (parent) key but **not** the referencing (child) column. For every FK, decide: if the parent is ever deleted/updated or the child is joined/filtered by that column, add an index whose leading column is the FK (or confirm an existing composite index leads with it).

### 4. Order columns to reduce padding (new tables only)

Place fixed-width columns largest-first (8-byte `bigint`/`timestamptz`, then 4-byte, 2-byte, 1-byte `boolean`), and variable-width `text`/`jsonb`/arrays last. Alignment padding otherwise wastes bytes on every row. Don't rewrite an existing table only for this.

### 5. Decide JSONB vs columns by access pattern

Columns for anything filtered, joined, constrained, or updated independently; `jsonb` for genuinely variable, read-mostly attributes. Index JSONB containment with GIN (`jsonb_path_ops` when you only need `@>`). Large values are TOASTed — updating one key rewrites the whole document.

### 6. Partition only for an operational driver

Partition when you need bulk retention drops (`DETACH`/`DROP` old partitions), or when one hot recent slice must stay small for vacuum and cache. Do not partition by size threshold alone — every query that cannot prune touches every partition and takes a lock on each, and very high partition counts exhaust the lock manager's fast path.

### 7. Write RLS policies the planner can index

Wrap session lookups so they evaluate once: `USING (tenant_id = (SELECT current_setting('app.tenant_id')::bigint))`, and index `tenant_id`. Remember custom `app.*` settings are caller-settable — for untrusted SQL clients, derive identity from `session_user` or a verified token, and use `FORCE ROW LEVEL SECURITY` so the table owner is also subject to policies.

### 8. Avoid subtransaction-heavy write patterns

Prefer `INSERT ... ON CONFLICT` over `SAVEPOINT`/PL/pgSQL `EXCEPTION` retry loops in hot paths; heavy subtransaction use causes `SubtransSLRU` contention, especially on replicas.

### 9. Apply naming hygiene

Unquoted lowercase `snake_case`; avoid reserved words (`user`, `order`, `group`); name constraints and indexes explicitly (`orders_customer_id_fkey`, `orders_created_at_idx`) so migrations can reference them.

## Rules

- `bigint` identity or UUIDv7 for growing tables — never `int4` or random UUIDv4 on hot inserts.
- `timestamptz` for instants; `numeric`/`bigint` for money; `text` + `CHECK` for lengths.
- Every FK gets an explicit index decision.
- Partition for retention or working-set reasons, never by default.
- RLS: wrap per-session calls in `(SELECT ...)` and index the policy column.
- `SECURITY DEFINER` functions must `SET search_path = pg_catalog, pg_temp`.

## Examples

**Orders table review.** Proposed: `id serial`, `created timestamp`, `amount float8`, `status varchar(20)`, `customer_id int REFERENCES customers`. Revised: `id bigint GENERATED ALWAYS AS IDENTITY`, `created_at timestamptz NOT NULL DEFAULT now()`, `amount_cents bigint NOT NULL`, `status text NOT NULL CHECK (status IN ('pending','paid','refunded'))`, `customer_id bigint NOT NULL REFERENCES customers` plus `CREATE INDEX orders_customer_id_idx ON orders (customer_id)` because customers are deleted under GDPR requests.

**Events with 90-day retention.** Range-partition by month on `created_at`; dropping an expired month is a metadata operation instead of a multi-hour `DELETE` that bloats the table.

## Common Mistakes

- **`timestamp` for UTC instants** — values shift when a session's `TimeZone` differs.
- **Assuming FKs are auto-indexed** — parent deletes then scan the whole child table.
- **`varchar(255)` everywhere** — no performance benefit in PostgreSQL; changing it can require a rewrite.
- **Partitioning a 5 GB table "for performance"** — adds planning overhead with no retention benefit.
- **Bare `current_setting()` in RLS** — evaluated per row and prevents index use.
- **Quoted mixed-case identifiers** — every query must quote them forever.

## When NOT to Use

- Engine-agnostic conceptual modeling (entities, normalization) — use `design-data-model` first.
- Altering busy existing tables — use `plan-zero-downtime-postgres-migration`.
- Choosing indexes for query patterns — use `design-postgres-indexes`.
- Other engines (MySQL, SQL Server): several rules (FK indexing, TOAST, RLS syntax) differ.
