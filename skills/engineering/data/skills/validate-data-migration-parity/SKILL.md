---
name: validate-data-migration-parity
description: Use when moving tables between databases or warehouses (Teradata, Oracle, Snowflake, Redshift, Postgres to a new platform), re-platforming a pipeline, or rewriting transformations, and you need evidence that the target data matches the source before cutover — not just that the load job succeeded.
source: Google, Data Validation Tool (open source) and BigQuery Migration Service validation docs; AWS DMS data validation docs; Martin Kleppmann, "Designing Data-Intensive Applications" (2017); DAMA International, "DAMA-DMBOK" (2nd ed., 2017) — data quality dimensions; google/skills bigquery-migration-validator (Apache-2.0)
tags: [data-migration, data-validation, reconciliation, checksums, cutover, data-quality]
related: [write-database-migration, design-data-quality-framework, design-data-pipeline, plan-incremental-codebase-port]
---

# Validate Data Migration Parity

Prove that migrated data matches its source in layers — schema, row counts, column aggregates, partition-level slices, then row-level hashes — read-only on both sides, investigating each mismatch before tolerating it.

## Why This Is Best Practice

**Adopted by:** Migration tooling from the major clouds (Google's open-source Data Validation Tool and BigQuery Migration Service validation, AWS DMS validation) implements the same layered comparison: schema, counts, aggregates, then row hashes.
**Impact:** A green load job says nothing about type coercion, timezone shifts, truncated strings, decimal precision loss, NULL vs empty string, or duplicate/missing rows from incremental loads — the defects that surface weeks after cutover in finance reports.
**Why best:** Spot-checking a few rows misses systematic defects; full row-by-row comparison of everything is expensive. Layering cheap checks first and drilling down only where they fail finds problems at a reasonable cost.

Sources: Google Data Validation Tool docs; AWS DMS validation docs; Kleppmann (2017); DAMA-DMBOK (2017)

## Steps

### 1. Define scope and acceptance criteria up front

List tables, their business criticality, and what "match" means per column (exact; numeric tolerance after documented precision change; timestamp normalized to UTC). Agree these with data owners before running checks.

### 2. Freeze or snapshot comparable points

Compare source and target at the same logical point in time (snapshot, CDC watermark, or quiesced load). Otherwise ongoing writes create false mismatches.

### 3. Compare schemas

Column names, order where it matters, types, nullability, precision/scale, collation, and default values. Flag every implicit type mapping (e.g. `NUMBER` → `FLOAT`, `TIMESTAMP` without timezone).

### 4. Compare row counts and aggregates

Per table: `COUNT(*)`; per column: `SUM`, `MIN`, `MAX`, `COUNT(DISTINCT)`, `COUNT` of NULLs, and length stats for strings. These run in seconds and catch most systematic errors.

### 5. Slice by partition

Repeat counts and aggregates grouped by date or another partition key. Mismatches concentrated in one slice point to a specific load batch, boundary condition, or timezone day-shift.

### 6. Row-level hash comparison where needed

For critical tables, or where aggregates differ, compute a normalized hash per row (consistent trimming, NULL encoding, number and timestamp formatting) keyed by primary key, then diff the key sets and hashes. Group mismatched cells by column to find the systematic cause.

### 7. Investigate before excluding

Every mismatch gets an explanation: a target bug to fix, an accepted, documented transformation, or a source data issue. Add tolerances or exclusions only with that explanation recorded.

### 8. Stay read-only and protect data

Validation runs only reads on both systems. Mismatch outputs contain real customer values — restrict access and expire them.

### 9. Re-run on every load and before cutover

Automate the checks so they run after each migration batch and once more at cutover; keep results as sign-off evidence.

## Rules

- Acceptance criteria per column are agreed before validating.
- Compare at the same logical point in time.
- Cheap checks first, row hashes where they're warranted.
- Normalize before hashing; differences in formatting are not data differences.
- No tolerance or exclusion without a recorded reason.
- Validation is read-only; mismatch outputs are sensitive.

## Examples

**Oracle to cloud warehouse:** Counts matched for all 120 tables, but `SUM(amount)` differed on three. Slicing by month showed the difference only in months with fractional cents; the target column had been mapped to a lower-scale decimal. Fixed the type and reloaded; aggregates matched exactly.

**Timestamp drift:** Row hashes mismatched on 4% of rows in an events table, all within an hour of midnight. Source stored local time without zone; loader assumed UTC. Normalized at load time; re-validation clean.

## Common Mistakes

- **Treating the load job's success as validation.**
- **Comparing live, changing systems** and chasing phantom mismatches.
- **Hashing raw rows** without normalizing formats — everything mismatches.
- **Raising tolerances until the report is green.**
- **Validating once** and not after the final incremental load.

## When NOT to Use

- Schema change migrations inside one database — use `write-database-migration`.
- Ongoing production data quality monitoring — use `design-data-quality-framework`.
