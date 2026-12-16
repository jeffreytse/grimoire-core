---
name: design-clickhouse-insert-strategy
description: Use when building ingestion into ClickHouse or a similar MergeTree columnar store — inserting row by row or in tiny batches, seeing "too many parts" errors or merge backlogs, running ALTER TABLE UPDATE/DELETE for routine changes, or scheduling OPTIMIZE TABLE FINAL to force deduplication.
source: ClickHouse documentation, "Best Practices" — Selecting an Insert Strategy, Use Asynchronous Inserts, Avoid Mutations, Avoid OPTIMIZE FINAL (clickhouse.com/docs/best-practices); ClickHouse docs, "ReplacingMergeTree" and "Lightweight DELETE"; ClickHouse/agent-skills clickhouse-best-practices (Apache-2.0)
tags: [clickhouse, data-ingestion, batching, async-inserts, mutations, olap]
related: [design-clickhouse-table-schema, design-data-pipeline, design-batch-processing-preset, apply-idempotent-operations]
---

# Design ClickHouse Insert Strategy

Shape writes to a MergeTree table as large, infrequent batches (or server-side buffered async inserts), and express updates and deletes as new rows or partition drops instead of mutations, so background merges keep up.

## Why This Is Best Practice

**Adopted by:** ClickHouse's official best-practices guide lists insert batching and mutation avoidance among its critical rules; Kafka/ClickPipes and most production ingestion connectors batch for the same reason.
**Impact:** Every INSERT creates a new data part on disk; background merges combine them. Thousands of single-row inserts create parts faster than merges can combine them, until ClickHouse throttles and then rejects inserts ("too many parts"). `ALTER TABLE UPDATE/DELETE` mutations rewrite whole parts, cannot be rolled back, and create I/O spikes.
**Why best:** The engine is optimized for append-and-merge. Working with that model — big batches, versioned rows, TTL and partition drops — gives predictable throughput without fighting the storage layer.

Sources: clickhouse.com/docs/best-practices (insert strategy, async inserts, mutations, OPTIMIZE); ClickHouse docs, ReplacingMergeTree; ClickHouse/agent-skills clickhouse-best-practices

## Steps

### 1. Measure the write shape

Rows per second, number of producers, latency the data must be queryable within, and how often existing rows change or must be removed.

### 2. Batch on the client when you control the producer

- Aim for thousands to around a hundred thousand rows per INSERT, at roughly one insert per second per table or less.
- Buffer in the application, a queue consumer, or a stream processor and flush on size or time, whichever comes first.
- Use the native or RowBinary format for high-volume clients where supported.

### 3. Use async inserts when many small producers cannot batch

Enable `async_insert = 1` so the server buffers small inserts and flushes them as one part. Keep `wait_for_async_insert = 1` (the default) when the caller needs to know the data was persisted; turning it off trades durability guarantees for latency.

### 4. Make inserts idempotent

Retries after timeouts can double-insert. Use deterministic batch contents with insert deduplication (on by default for replicated tables, based on block hashes) or a `ReplacingMergeTree` keyed by a natural ID so replays converge.

### 5. Model updates as new versions

- Frequent updates → `ReplacingMergeTree(version)`: insert the new version of the row; read the latest with `FINAL` or `argMax(col, version)` grouping.
- State that flips on and off → `CollapsingMergeTree` / `VersionedCollapsingMergeTree`.
- Occasional corrections → lightweight `UPDATE`/`DELETE` where your version supports it, not `ALTER TABLE ... UPDATE`.

### 6. Delete by lifecycle, not by row

Use `TTL` for retention and `ALTER TABLE ... DROP PARTITION` for bulk removal. Reserve lightweight `DELETE FROM` for rare targeted removals (for example, privacy requests).

### 7. Let merges work; monitor parts

Do not schedule `OPTIMIZE TABLE ... FINAL` to force deduplication — it rewrites data and competes with normal merges. Monitor active parts per partition in `system.parts` and alert well before the configured insert-throttling thresholds.

## Rules

- NEVER insert row-by-row into a MergeTree table in production.
- NEVER use `ALTER TABLE UPDATE` / `DELETE` mutations as a routine write path.
- NEVER rely on `OPTIMIZE ... FINAL` as part of the pipeline.
- ALWAYS batch on the client or enable async inserts for small, frequent writes.
- ALWAYS design retries so a replayed batch cannot create duplicates.

## Examples

**Per-event inserts:** An API wrote each click with its own INSERT (about 2,000/s). Parts piled up and inserts began failing. Fix: a queue consumer flushing every 50,000 rows or 2 seconds; part count stabilized.

**Status updates:** Order status changes ran `ALTER TABLE orders UPDATE status = ... WHERE id = ...` hundreds of times per minute, saturating disk. Rebuilt as `ReplacingMergeTree(updated_at) ORDER BY order_id`; each change inserts a new row, dashboards read `argMax(status, updated_at)`.

**Retention:** A nightly `DELETE WHERE ts < now() - INTERVAL 90 DAY` mutation replaced by `TTL ts + INTERVAL 90 DAY` on a monthly-partitioned table.

## Common Mistakes

- **Tiny batches of 10–100 rows** — still far too many parts.
- **Async inserts with `wait_for_async_insert = 0`** in pipelines that assume acknowledged writes are durable.
- **Expecting `ReplacingMergeTree` to deduplicate immediately** — it deduplicates at merge time; queries must use `FINAL` or aggregation.
- **Scheduled `OPTIMIZE FINAL`** to "clean up" duplicates.
- **Retrying a failed batch with different row grouping**, defeating block-hash deduplication.

## When NOT to Use

- Choosing sort key, partitioning, and column types — use `design-clickhouse-table-schema`.
- Transactional row-level updates with strict read-after-write consistency — use a row store such as PostgreSQL.
- Designing the overall upstream pipeline topology — use `design-data-pipeline`.
