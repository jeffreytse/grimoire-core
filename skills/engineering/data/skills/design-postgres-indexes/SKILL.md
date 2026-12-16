---
name: design-postgres-indexes
description: Use when adding, reviewing, or pruning PostgreSQL indexes — choosing B-tree versus GIN, GiST, BRIN or hash, ordering composite index columns, deciding on partial, expression, or covering (INCLUDE) indexes, or when a hot table has accumulated many indexes and writes, WAL, or HOT-update ratio are degrading.
source: PostgreSQL Global Development Group, PostgreSQL 17/18 Documentation, Chapter 11 "Indexes" (Index Types, Multicolumn, Partial, Expression, Index-Only Scans and Covering Indexes) and "Heap-Only Tuples (HOT)"; Markus Winand, "SQL Performance Explained" / use-the-index-luke.com; postgres-ai/postgresai postgres-query-tuning (Apache-2.0)
tags: [postgresql, indexing, btree, gin, covering-index, partial-index, write-amplification]
related: [optimize-postgres-slow-query, design-postgres-schema, plan-zero-downtime-postgres-migration, write-sql-query, design-data-model]
---

# Design Postgres Indexes

Derive each index from a concrete query shape — equality columns first, range or sort last, narrowed with partial or covering clauses where it pays — and keep the total count on hot tables lean, because every index taxes every write.

## Why This Is Best Practice

**Adopted by:** The PostgreSQL manual's chapter on indexes and Markus Winand's *SQL Performance Explained* (use-the-index-luke.com) are the standard references for multicolumn ordering, partial and covering indexes; `CREATE INDEX CONCURRENTLY` is the documented way to build indexes on live tables.
**Impact:** A correctly ordered composite index turns `WHERE ... ORDER BY ... LIMIT` from a sort of thousands of rows into reading a few index entries. Conversely each extra index adds write amplification, WAL volume, vacuum work, and can disable HOT (heap-only tuple) updates for every column it covers.
**Why best:** "Index every column in WHERE" produces many single-column indexes the planner rarely combines well, while slowing writes. Indexing from query shapes gives fewer, better indexes; auditing removes the dead weight.

Sources: PostgreSQL Documentation ch. 11 "Indexes", README.HOT; Winand, *SQL Performance Explained* (2012); postgres-ai/postgresai

## Steps

### 1. Start from the queries, not the table

List the top queries touching the table (from `pg_stat_statements` by total time). For each, write down: equality predicates, range predicates, `ORDER BY` (with direction and `NULLS`), `LIMIT`, and the columns returned.

### 2. Pick the index type by operator

| Access pattern | Type |
|---|---|
| `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, prefix `LIKE 'abc%'` | B-tree (default) |
| JSONB containment, arrays, full-text `@@`, trigram similarity | GIN |
| Ranges, geometry, exclusion constraints, nearest-neighbor | GiST (or SP-GiST) |
| Huge append-only table, column correlated with physical order (e.g. `created_at`) | BRIN |
| Equality only, no ordering, very large keys | Hash (rarely better than B-tree) |

### 3. Order composite columns: equality, then range/sort

`WHERE tenant_id = $1 AND status = $2 ORDER BY created_at DESC LIMIT 20` → `(tenant_id, status, created_at DESC)`. A range column placed before an equality column stops the index from serving the rest of the predicate efficiently. Match `ORDER BY` direction and `NULLS FIRST/LAST` so the planner can skip the sort.

### 4. Narrow with partial and expression indexes

- Skewed predicates: `CREATE INDEX ... ON jobs (run_at) WHERE status = 'pending'` indexes only the small hot slice.
- Function predicates: `WHERE lower(email) = $1` needs an index on `(lower(email))`; run `ANALYZE` afterwards so the planner has statistics for the expression.

### 5. Cover only when heap fetches dominate

Add `INCLUDE (col)` to enable index-only scans when `EXPLAIN (ANALYZE, BUFFERS)` shows many `Heap Fetches` for a hot read. Index-only scans also need a well-vacuumed visibility map. Do not `INCLUDE` frequently updated columns — that breaks HOT.

### 6. Protect HOT updates on hot tables

An update is HOT only when no indexed column changes (summarizing BRIN indexes excepted). Check `n_tup_hot_upd / n_tup_upd` in `pg_stat_user_tables`; if it falls after a new index, the index is covering a churning column.

### 7. Build and drop online

On live tables use `CREATE INDEX CONCURRENTLY` / `DROP INDEX CONCURRENTLY`, outside a transaction block, with an explicit name. If a concurrent build fails, it leaves an `INVALID` index — drop it and retry.

### 8. Audit and prune periodically

Candidates for removal: `idx_scan = 0` in `pg_stat_user_indexes` over a full business cycle on the primary **and every replica**, and indexes that are a left-prefix duplicate of another. Never drop indexes backing primary keys, unique or exclusion constraints, or the only index on an FK column. Save the `CREATE INDEX CONCURRENTLY` statement as rollback before dropping.

## Rules

- Every index traces to a named query.
- Equality columns first, range/sort columns last, matching sort direction.
- Prefer one good composite index over several single-column ones.
- Build and drop with `CONCURRENTLY` on live tables.
- Check usage on all replicas before dropping.
- Keep churning columns out of indexes on update-heavy tables.

## Examples

**Feed query.** `SELECT id, title FROM posts WHERE author_id = $1 AND published ORDER BY published_at DESC LIMIT 20` was sorting 40k rows per call. Index `CREATE INDEX CONCURRENTLY posts_author_pub_idx ON posts (author_id, published_at DESC) WHERE published` — plan becomes an index scan reading ~20 entries.

**Over-indexed table.** A `sessions` table had 11 indexes, HOT ratio near zero, and high WAL. Usage audit across primary and two replicas found four never-scanned indexes and one duplicate prefix; dropping them (with saved rollback DDL) restored HOT updates on `last_seen_at`.

## Common Mistakes

- **Range column first in a composite index** — the equality filter after it can't narrow the scan.
- **Indexing a low-selectivity boolean alone** — use it as a partial-index predicate instead.
- **Forgetting `ANALYZE` after an expression index** — planner lacks stats and ignores it.
- **Dropping an "unused" index checked only on the primary** — replicas served the reads.
- **Non-concurrent `CREATE INDEX` on a live table** — blocks writes for the whole build.

## When NOT to Use

- Diagnosing one slow query end-to-end — start with `optimize-postgres-slow-query`, which may lead here.
- Tiny tables (a few pages) where sequential scans are cheapest.
- Write-only staging/ingest tables where read latency doesn't matter; build indexes after the load.
