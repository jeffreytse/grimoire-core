---
name: audit-data-lineage-impact
description: Use when you are about to change, deprecate, backfill, or pause a table, view, or pipeline in a data warehouse or lakehouse — or one is already broken or stale — and you need to know which downstream tables, dashboards, ML features, and consumers will be affected and who owns them.
source: OpenLineage specification (LF AI & Data); Google Cloud Dataplex data lineage docs; dbt docs — exposures and `state:modified+` selection; DAMA International, "DAMA-DMBOK" (2nd ed., 2017) — metadata management; google/skills datalineage-bigquery-asset-impact-analysis, datalineage-summary (Apache-2.0)
tags: [data-lineage, impact-analysis, blast-radius, data-governance, metadata, change-management]
related: [design-data-governance-policy, design-data-quality-framework, design-data-pipeline, plan-api-deprecation, design-data-mesh-architecture]
---

# Audit Data Lineage Impact

Before touching a data asset, walk its downstream lineage to a sufficient depth, classify each dependent by directness and criticality, confirm the gaps lineage can't see, and notify owners — so changes and incidents have a known blast radius.

## Why This Is Best Practice

**Adopted by:** Lineage is a core metadata-management capability in DAMA-DMBOK; OpenLineage is the open standard emitted by Airflow, Spark, dbt and others; cloud catalogs (Dataplex, Unity Catalog, Purview) and dbt (exposures, graph selectors) expose downstream graphs specifically for impact analysis.
**Impact:** Most data incidents propagate silently: a renamed column or a stale upstream table breaks a dashboard or model three hops away, discovered by a stakeholder. Knowing the blast radius beforehand turns that into a planned, communicated change.
**Why best:** Asking around ("does anyone use this table?") misses consumers nobody remembers; automated lineage plus a check for its blind spots is both faster and more complete.

Sources: OpenLineage spec; Dataplex lineage docs; dbt docs (exposures, node selection); DAMA-DMBOK (2017)

## Steps

### 1. Identify the asset precisely

Fully qualified name (project/database, schema/dataset, table/view), and what change is planned or what broke: schema change, semantic change, deletion, delayed refresh, backfill.

### 2. Retrieve downstream lineage

Query the lineage source (catalog API, OpenLineage backend, dbt manifest) in the downstream direction to a meaningful depth (several hops). Include the transformation processes on each edge, not just tables.

### 3. Classify impact

| Class | Meaning |
|-------|---------|
| Direct (depth 1) | Reads the asset itself — will break or change first |
| Indirect (depth > 1) | Affected through intermediates — may break or silently change |
| Critical | Feeds executive/finance reporting, customer-facing features, ML models in production, regulatory outputs |

For column-level changes, use column-level lineage where available to exclude dependents that don't read the affected column.

### 4. Cover lineage blind spots

Automated lineage typically misses: BI tools querying via extracts or custom SQL, notebooks and ad hoc scripts, external consumers via exports or shares, reverse-ETL syncs, and cross-system hops without lineage emitters. Supplement with query/access logs (who read this table recently) and the BI tool's own usage metadata.

### 5. Identify owners

Map each impacted asset to an owner (catalog ownership, dbt `meta.owner`, data contracts). Unowned critical assets are themselves a finding.

### 6. Decide and communicate

For planned changes: choose additive/versioned changes where possible, give owners notice proportional to impact, and schedule. For incidents: notify owners of affected critical assets immediately with expected recovery time and whether data already consumed is wrong.

### 7. Record the analysis

Write a short report: asset, change, depth searched, direct/indirect/critical dependents with owners, blind spots checked, decision. Attach it to the change ticket.

## Rules

- No destructive or semantic change to a shared asset without a downstream lineage check.
- Search beyond depth 1; indirect dependents break too.
- Check access logs and BI metadata for consumers lineage can't see.
- Every critical dependent has an owner who is told.
- State the search depth and sources in the report.

## Examples

**Renaming a column in `orders`:** Lineage showed 6 direct and 19 indirect dependents; column-level lineage narrowed to 4 that read the column, including the revenue dashboard and a churn model feature. Query logs revealed an analyst notebook not in lineage. Plan: add the new column, dual-write for one release, migrate the 5 consumers, then drop the old column.

**Stale upstream table during an incident:** The ingestion job for `events_raw` failed overnight. Impact analysis flagged two critical dependents (daily finance report, fraud-scoring features). Owners notified within 30 minutes; finance report publication delayed rather than published with partial data.

## Common Mistakes

- **Stopping at depth 1.**
- **Trusting lineage as complete** — notebooks, extracts, and exports are invisible.
- **Table-level lineage for a column change** — overstates impact and causes alert fatigue.
- **Notifying everyone generically** instead of the owners of critical assets.
- **Deleting first, analyzing after the complaints.**

## When NOT to Use

- Designing governance roles and policies — use `design-data-governance-policy`.
- Deprecating a service API — use `plan-api-deprecation`.
