---
name: optimize-mongodb-query-indexes
description: Use when a MongoDB query or aggregation is slow — explain() shows COLLSCAN or an in-memory SORT stage, totalKeysExamined or totalDocsExamined is far above nReturned, slow-query logs or a performance advisor flag a query shape, or a collection has piled up overlapping indexes.
source: MongoDB documentation, "The ESR (Equality, Sort, Range) Guideline", "Compound Indexes", "Covered Queries", "Explain Results", and "Aggregation Pipeline Optimization" (mongodb.com/docs/manual); mongodb/agent-skills mongodb-query-optimizer (Apache-2.0)
tags: [mongodb, indexing, query-optimization, explain-plan, esr-rule, performance]
related: [design-mongodb-document-schema, design-postgres-indexes, optimize-postgres-slow-query, configure-mongodb-client-connections]
---

# Optimize MongoDB Query Indexes

Diagnose a slow MongoDB query from its explain plan and fix it with a compound index ordered Equality → Sort → Range (covering the query where possible), rewriting operators that cannot use indexes.

## Why This Is Best Practice

**Adopted by:** The ESR guideline is MongoDB's official rule for compound index field order; MongoDB's Performance Advisor and its official query-optimizer agent skill both recommend indexes on this basis.
**Impact:** A query that examines tens of thousands of keys to return a hundred documents, or sorts in memory, consumes CPU and cache on every call and fails outright when an in-memory sort exceeds its memory limit. Each extra index also slows every write, so piling on single-field indexes is not a fix.
**Why best:** Reading `explain("executionStats")` gives a measurable target — the ratio of keys and documents examined to documents returned — so the index can be designed for the actual query shape and verified, rather than guessed.

Sources: MongoDB docs, ESR Guideline, Compound Indexes, Covered Queries, Explain Results, Aggregation Pipeline Optimization; mongodb/agent-skills mongodb-query-optimizer

## Steps

### 1. Pick the queries that matter

From slow-query logs or the profiler, rank query shapes by total time (frequency × duration). Optimize frequent-and-slow shapes first.

### 2. Read the plan

Run `explain("queryPlanner")` first; on small or already-indexed collections follow with `explain("executionStats")`. Note:

- `COLLSCAN` (no index) or `SORT` stage (in-memory sort).
- `totalKeysExamined` and `totalDocsExamined` vs `nReturned` — the closer to 1:1, the better.
- Which existing index the planner chose and why others were rejected.

### 3. Design the compound index with ESR

1. **Equality** fields first (`status: "shipped"`, small `$in` lists).
2. **Sort** fields next, in the query's sort direction (or its exact reverse).
3. **Range** fields last (`$gt`, `$lt`, `$ne`, large `$in`, anchored regex).

For `find({status, region}).sort({date: -1})` with a date range: `{status: 1, region: 1, date: -1}`. If the equality predicate is barely selective and the range is very selective, test Equality → Range → Sort as well.

### 4. Cover the query when feasible

If the projection asks only for indexed fields and excludes `_id` (unless `_id` is in the index), the query is answered from the index without fetching documents. Check for `totalDocsExamined: 0`.

### 5. Rewrite index-hostile predicates

- Unanchored or case-insensitive `$regex` → anchored, case-sensitive prefix, a case-insensitive collation index, or a search index.
- `$where` / server-side JavaScript → `$expr` with native operators.
- `$exists` / null checks → a sparse or partial index.
- Mixed sort directions → an index matching the exact directions.
- Query collation must match the index collation.

### 6. Optimize aggregation pipelines

Put `$match` and `$sort` at the start so they can use indexes; `$project` away unused fields early; filter before `$lookup` and make sure the foreign field is indexed.

### 7. Verify, then prune

Re-run `executionStats` and confirm the ratio improved and the `SORT` stage is gone. Drop indexes that are prefixes of new ones or show no usage in `$indexStats`, after checking they are not needed for uniqueness or TTL.

## Rules

- ALWAYS base an index on an explain plan, not intuition.
- ORDER compound index fields Equality → Sort → Range by default.
- NEVER add an index without checking for an existing one it duplicates or prefixes.
- Keep index count per collection modest — every index costs write throughput and memory.
- Present index changes as suggestions with reasoning; build them on production in a controlled window.

## Examples

**Orders listing:** `db.orders.find({status: "shipped", region: "US"}).sort({date: -1}).limit(100)` used `{status: 1}`, examined 50,000 keys for 100 results, and sorted in memory. New index `{status: 1, region: 1, date: -1}`: keys examined ≈ results returned, no SORT stage.

**Covered lookup:** A product grid projected `{category, inStock, price}` but left `_id` included. Adding `_id: 0` with index `{category: 1, inStock: 1, price: 1}` made it a covered query.

**Search box:** `{name: /smith/i}` scanned the collection. Replaced with an Atlas Search / text index for free-text search, and an anchored `^Smith` prefix query for the autocomplete path.

## Common Mistakes

- **Range field before the sort field**, forcing an in-memory sort.
- **One single-field index per filter field**, hoping the planner combines them.
- **Optimizing a query that runs once a day** while a frequent one burns CPU.
- **Forgetting `_id: 0`** and losing a covered query.
- **Dropping an index** that backs a unique constraint or TTL.

## When NOT to Use

- The schema itself forces `$lookup` chains or unbounded arrays — fix the model with `design-mongodb-document-schema`.
- Latency comes from connection pool exhaustion or timeouts — use `configure-mongodb-client-connections`.
- PostgreSQL slow queries — use `optimize-postgres-slow-query`.
