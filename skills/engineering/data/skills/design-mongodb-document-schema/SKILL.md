---
name: design-mongodb-document-schema
description: Use when designing or reviewing a MongoDB (or other document database) data model — porting relational tables one-to-one into collections, deciding embed vs reference, arrays that grow without bound toward the 16MB document limit, pipelines full of $lookup, or inconsistent document shapes with no validation.
source: MongoDB documentation, "Data Modeling" and "Building with Patterns" series (mongodb.com/docs/manual/data-modeling); MongoDB docs, "Schema Validation" ($jsonSchema); MongoDB docs, "BSON Document Size Limit"; mongodb/agent-skills mongodb-schema-design (Apache-2.0)
tags: [mongodb, document-database, schema-design, data-modeling, embedding, nosql]
related: [design-nosql-partition-key, optimize-mongodb-query-indexes, design-data-model, design-postgres-schema, write-database-migration]
---

# Design MongoDB Document Schema

Model documents around how the application reads and writes data — store together what is accessed together, embed bounded related data, reference unbounded or independently-lived data — and enforce shape with schema validation.

## Why This Is Best Practice

**Adopted by:** MongoDB's official data-modeling documentation and its "Building with Patterns" catalog (bucket, computed, extended reference, outlier, subset, schema versioning); MongoDB's own agent skill states that bad schema is the root cause of most MongoDB performance and cost problems and cannot be fixed by indexes alone.
**Impact:** Copying a normalized relational schema into collections turns every page view into several `$lookup` stages or round trips. Unbounded embedded arrays grow documents until updates slow and writes hit the hard 16MB BSON limit. Without validation, document shapes drift and every reader carries defensive code.
**Why best:** Document databases give atomicity and locality at the document level. Designing documents to match the dominant queries uses that strength; designing them to match an entity-relationship diagram throws it away.

Sources: MongoDB docs, Data Modeling and Building with Patterns; MongoDB docs, Schema Validation; mongodb/agent-skills mongodb-schema-design

## Steps

### 1. Write down the access patterns first

For each screen or API endpoint: which entities are read together, which are written together, read/write ratio, and growth rates (how many comments per post, events per device). If a system already runs, combine slow-query logs (what is slow) with query statistics (what is frequent) and focus on queries that are both.

### 2. Decide embed vs reference per relationship

| Relationship | Typical choice |
|---|---|
| One-to-one, always read together | Embed |
| One-to-few, bounded, read with parent | Embed an array |
| One-to-many, large or growing, or read independently | Reference (child stores parent ID) |
| Many-to-many | References, often on the side that is queried |

Embed when atomic updates across the parent and child are needed; reference when the child has its own lifecycle or is shared by many parents.

### 3. Bound every array

Any array that can grow without limit (logs, comments, readings) moves to its own collection or uses the bucket pattern (one document per device per hour, with a capped item count). Keep a rough estimate of maximum document size.

### 4. Apply the patterns that fit the workload

- **Extended reference:** copy a few frequently-read fields (customer name) into the referencing document to avoid a lookup; accept and plan for update fan-out.
- **Computed:** maintain totals or counts on write instead of aggregating on every read.
- **Subset:** embed the most recent N items, keep the full history elsewhere.
- **Outlier:** handle the rare huge parent (a celebrity with millions of followers) with an overflow document instead of designing everything for the outlier.
- **Polymorphic:** keep similar entity variants in one collection with a type discriminator rather than one collection per variant.
- **Time series:** use native time-series collections or buckets for high-frequency measurements.

### 5. Add schema validation

Define a `$jsonSchema` validator with required fields, types, enums, and array size limits. On existing collections start with `validationLevel: "moderate"` and `validationAction: "warn"`, fix violators, then tighten to `strict`/`error`.

### 6. Plan for evolution

Add a `schemaVersion` field; let readers handle old and new versions and migrate lazily on write or with a background job, instead of big-bang migrations.

### 7. Verify against real data

Sample document sizes and array lengths (`$bsonSize`, `$size` in an aggregation), check `explain()` for the top queries, and revisit the model when access patterns change.

## Rules

- Design from queries, not from an entity diagram.
- NEVER embed an unbounded array.
- PREFER embedding for data always read with its parent; reference data with an independent lifecycle.
- ALWAYS add `$jsonSchema` validation to collections that matter.
- Duplicate data deliberately (extended reference) only with a plan to keep copies in sync.

## Examples

**Relational port:** `users`, `addresses`, `phones`, and `preferences` collections each joined on every profile load. Addresses (≤5), phones (≤3), and preferences were embedded in `users`; the profile endpoint went from four lookups to one document read and updates became atomic.

**Unbounded array:** `devices.readings[]` grew to millions of entries and writes slowed. Replaced with a time-series collection keyed by `deviceId` and timestamp; the device document keeps only the latest reading (subset pattern).

**Outlier:** Most products have a few dozen reviews; three have tens of thousands. Reviews stay referenced in their own collection; product documents embed the ten most recent plus a computed `reviewCount` and `avgRating`.

## Common Mistakes

- **One collection per relational table** with `$lookup` everywhere.
- **Embedding "just because"** data that is updated independently by many writers, causing contention on one document.
- **Collection per tenant or per type** for homogeneous data, multiplying indexes and connections.
- **Extended references with no update path** when the source field changes.
- **Ignoring the 16MB limit** until a production write fails.

## When NOT to Use

- Choosing a shard key or partition key for a distributed collection — use `design-nosql-partition-key`.
- Fixing a slow query whose model is already sound — use `optimize-mongodb-query-indexes`.
- Data that is highly relational with ad-hoc joins across many entities — consider a relational model (`design-data-model`).
