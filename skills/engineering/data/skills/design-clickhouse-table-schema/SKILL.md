---
name: design-clickhouse-table-schema
description: Use when writing a CREATE TABLE for ClickHouse or another MergeTree-style columnar store, or reviewing one — choosing ORDER BY / PRIMARY KEY columns, partition key, column types, Nullable vs defaults, LowCardinality — or when queries scan far more granules than they return or inserts fail with "too many parts".
source: ClickHouse documentation, "Best Practices" — Choosing a Primary Key, Select Data Types, Choosing a Partitioning Key (clickhouse.com/docs/best-practices); ClickHouse docs, "MergeTree table engine"; ClickHouse/agent-skills clickhouse-best-practices (Apache-2.0)
tags: [clickhouse, olap, columnar-database, schema-design, primary-key, partitioning, data-types]
related: [design-clickhouse-insert-strategy, optimize-warehouse-query-cost, design-data-pipeline, design-postgres-schema]
---

# Design ClickHouse Table Schema

Design a MergeTree table by fixing the sort key from the dominant query filters first, then choosing the tightest native types and a coarse, bounded partition key — because the sort key cannot be changed in place and drives almost all read performance.

## Why This Is Best Practice

**Adopted by:** ClickHouse Inc.'s official best-practices guide and agent skills rank primary-key selection and data-type selection as the two highest-impact schema decisions; the same sparse-index and part-merge mechanics apply to other MergeTree-derived and columnar engines.
**Impact:** ClickHouse's primary index is sparse — one entry per granule (8,192 rows by default) — so a filter can skip data only when it matches a prefix of the `ORDER BY`. A sort key that leads with a UUID makes every query a full scan. Over-fine partitions multiply parts until inserts are rejected with "too many parts".
**Why best:** Row-store intuition (surrogate primary key first, partition for query speed, Nullable everywhere) is actively wrong for a columnar MergeTree. Designing from query patterns and cardinality gets compression and pruning right on day one, before rewriting the table means re-ingesting all data.

Sources: clickhouse.com/docs/best-practices; ClickHouse docs, MergeTree engine; ClickHouse/agent-skills clickhouse-best-practices

## Steps

### 1. Collect the query patterns before writing DDL

List the top queries by frequency and cost: which columns appear in `WHERE`, `GROUP BY`, and time ranges. The `ORDER BY` is effectively immutable — changing it requires creating a new table and re-inserting data — so decide it now.

### 2. Pick ORDER BY columns from filters, ordered low to high cardinality

- Include the columns most queries filter on.
- Order them roughly low cardinality → coarse time → higher cardinality: `ORDER BY (tenant_id, event_type, toDate(ts), user_id)`.
- Put unique IDs last, or leave them out unless point lookups need them.
- Use `toDate(ts)` or `toStartOfHour(ts)` instead of raw timestamps when day/hour filtering suffices.
- Keep `PRIMARY KEY` a prefix of `ORDER BY` when you need extra sort columns for compression without bloating the index.

### 3. Use the tightest native types

- Native types instead of `String` for everything: `DateTime`/`Date`, `UInt*`/`Int*`, `UUID`, `IPv4`, `Decimal`.
- Smallest width that fits the real range (`UInt8` for a status code, `UInt32` for a counter that cannot exceed four billion).
- `LowCardinality(String)` for strings with roughly under ten thousand distinct values; `Enum` when the set is fixed and should be validated.
- Avoid `Nullable` — it adds a separate null-mask column and slows processing; use a `DEFAULT` sentinel unless null carries real meaning.

### 4. Partition for data lifecycle, not for query speed

- Partition by a coarse time unit (usually month) so you can drop or move old data with `DROP PARTITION` / TTL.
- Keep the total partition count bounded (low hundreds to about a thousand); never partition by user, tenant, or other high-cardinality keys.
- When in doubt, start without a partition key — the sort key already prunes by time if time is in it.

### 5. Pick the engine for the update pattern

- Append-only facts → `MergeTree`.
- Rows that get "updated" → `ReplacingMergeTree(version)` with a version column, insert new versions instead of mutating.
- Pre-aggregated rollups → `AggregatingMergeTree` / `SummingMergeTree` fed by materialized views.
- Use typed columns for known fields; reserve the `JSON` type for genuinely dynamic attributes.

### 6. Verify with the real query plan

Load representative data, then run `EXPLAIN indexes = 1` on the top queries and check that granules read are a small fraction of the total. Add a data-skipping index only for important filters that cannot be in the sort key.

## Rules

- NEVER create the table before the sort key has been derived from real query filters.
- NEVER lead ORDER BY with a high-cardinality unique ID.
- NEVER partition by a high-cardinality column.
- PREFER `LowCardinality`, narrow integers, and `DEFAULT` values over `String`, wide types, and `Nullable`.
- ALWAYS confirm pruning with `EXPLAIN indexes = 1` on representative data.

## Examples

**UUID-first sort key:** `ORDER BY (event_id, ts)` on 2B events; dashboards filtering `event_type = 'purchase' AND ts > now() - INTERVAL 7 DAY` read every granule. Rebuilt as `ORDER BY (event_type, toDate(ts), user_id)` — the same query now reads only the granules for one event type over seven days.

**Partition explosion:** `PARTITION BY (customer_id, toDate(ts))` produced hundreds of thousands of parts and "too many parts" insert errors. Changed to `PARTITION BY toYYYYMM(ts)` with `customer_id` moved into the sort key.

**Types:** `status String` (five values) → `LowCardinality(String)`; `country Nullable(String)` → `LowCardinality(String) DEFAULT ''`; `amount Float64` → `Decimal(18, 2)` for money.

## Common Mistakes

- **Treating `PRIMARY KEY` as a uniqueness constraint** — ClickHouse does not enforce uniqueness; duplicates are deduplicated only by Replacing engines at merge time.
- **Daily partitions kept for years**, growing the part count without bound.
- **`Nullable` on every column** copied from an upstream relational schema.
- **Filtering on columns not in the sort key prefix** and expecting index use.
- **Copying a normalized OLTP model** and relying on many large JOINs instead of denormalizing or using dictionaries.

## When NOT to Use

- Designing ingestion batching, updates, or deletes — use `design-clickhouse-insert-strategy`.
- Row-oriented transactional schemas — use `design-postgres-schema` or `design-data-model`.
- Reducing scan cost in BigQuery, Snowflake, or Redshift — use `optimize-warehouse-query-cost`.
