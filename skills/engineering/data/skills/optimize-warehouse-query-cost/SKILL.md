---
name: optimize-warehouse-query-cost
description: Use when cloud data warehouse spend (BigQuery, Snowflake, Redshift, Databricks SQL, Athena) is climbing, a few dashboards or scheduled queries scan terabytes each run, queries filter on a date but still read the whole table, or analysts routinely run SELECT * against large fact tables.
source: Google Cloud, BigQuery docs — "Introduction to optimizing query performance", "Partitioned tables", "Clustered tables", "Estimate and control costs"; Snowflake docs — "Micro-partitions and data clustering", "Query profile"; AWS, Amazon Athena and Redshift performance tuning docs; Kimball & Ross, "The Data Warehouse Toolkit" (3rd ed., 2013); google/skills bigquery-optimization (Apache-2.0)
tags: [data-warehouse, query-optimization, partitioning, clustering, finops, sql-cost]
related: [write-sql-query, design-data-model, design-data-pipeline, optimize-cloud-spend]
---

# Optimize Warehouse Query Cost

Find the queries and tables that drive warehouse spend, make the engine read less data (column pruning, partition pruning, clustering, pre-aggregation), make it compute less, and put guardrails in place so expensive patterns can't come back.

## Why This Is Best Practice

**Adopted by:** BigQuery, Snowflake, Redshift, Databricks and Athena all publish the same core guidance — select only needed columns, partition and cluster on common filters, filter on the partition column, pre-aggregate hot paths — because columnar engines bill or allocate capacity by data scanned or compute used.
**Impact:** In columnar storage, unreferenced columns and pruned partitions are never read, so a correctly filtered query on a well-partitioned table can read a small fraction of the bytes of the naïve version and return the same answer.
**Why best:** Buying more capacity or reservations hides inefficiency; per-query fixes driven by the warehouse's own job metadata target the small set of workloads that dominate cost.

Sources: BigQuery, Snowflake, Redshift and Athena performance and cost docs; Kimball & Ross, *The Data Warehouse Toolkit* (2013)

## Steps

### 1. Find the expensive workloads

Query the warehouse's job history (e.g. `INFORMATION_SCHEMA.JOBS`, `QUERY_HISTORY`, `STL_QUERY`) for bytes scanned or compute time grouped by query fingerprint, user/service account, and table. Recurring queries (dashboards, schedules, dbt models) usually dominate.

### 2. Read only the columns you need

Replace `SELECT *` with explicit columns, especially on wide fact tables. `LIMIT` does not reduce bytes scanned on most columnar engines — the columns are still read.

### 3. Make partition pruning happen

Partition large tables on the column most queries filter by (usually event date/time). Filter directly on that column with constant or parameter values — wrapping it in a function (`EXTRACT`, casts to string) or filtering via a joined dimension can prevent pruning. Consider requiring a partition filter on the largest tables.

### 4. Cluster/sort on secondary filters

Cluster (BigQuery), define clustering keys (Snowflake), or sort keys (Redshift) on high-cardinality columns frequently used in filters and joins (customer_id, tenant_id), ordered by filter frequency. Don't over-partition small tables — tiny partitions add overhead.

### 5. Reduce compute

- Filter and pre-aggregate before joining large tables.
- Avoid repeated evaluation of the same expensive CTE; materialize to a temp table when reused.
- Use approximate aggregates (`APPROX_COUNT_DISTINCT`) where exactness isn't required.
- Prefer `LIKE` or search indexes over regex where they suffice.
- Add `LIMIT` to `ORDER BY` for top-N; remove `ORDER BY` from table-creation statements.

### 6. Pre-compute hot paths

For dashboards hitting the same aggregates, build incremental summary tables or materialized views refreshed on a schedule, and point BI tools at them. Enable result caching where available.

### 7. Choose the right pricing/capacity model

Compare on-demand vs reserved/committed capacity using actual usage; separate workloads (ELT, BI, ad hoc) into different reservations/warehouses so one can't starve the others. Auto-suspend idle compute.

### 8. Add guardrails

Per-user or per-project query byte limits, dry-run/estimate checks in CI for dbt models, cost dashboards by team, and alerts on sudden scan increases.

### 9. Verify equivalence

Check that rewritten queries return identical results (row counts, aggregates) before replacing the original, and measure bytes/compute before and after.

## Rules

- Attribute cost by query fingerprint before optimizing.
- No `SELECT *` on large tables in production queries.
- Filter on the partition column directly.
- Partition on the dominant time filter; cluster on dominant secondary filters.
- Dashboards read summary tables, not raw facts.
- Every rewrite is verified for identical results.

## Examples

**Dashboard scanning 2 TB per refresh:** It ran `SELECT *` on an unpartitioned events table every 15 minutes. Partitioned by `event_date`, clustered by `tenant_id`, replaced with an hourly incremental summary table; dashboard now reads a few GB per refresh with identical numbers.

**Date filter not pruning:** `WHERE CAST(event_ts AS STRING) LIKE '2024-06%'` read every partition. Rewritten as `WHERE event_ts >= '2024-06-01' AND event_ts < '2024-07-01'`; scan dropped to one month of data.

## Common Mistakes

- **Using `LIMIT` to save cost** on columnar engines.
- **Functions on the partition column** that disable pruning.
- **Partitioning on a column nobody filters by.**
- **Buying capacity first**, optimizing never.
- **Rewrites without result verification.**

## When NOT to Use

- Writing correct, readable SQL in general — use `write-sql-query`.
- OLTP database index tuning — different engine model.
- Modeling the warehouse schema — use `design-data-model`.
