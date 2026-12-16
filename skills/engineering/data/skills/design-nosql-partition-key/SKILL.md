---
name: design-nosql-partition-key
description: Use when creating a container or table in a partitioned NoSQL store (Azure Cosmos DB, Amazon DynamoDB, Cassandra, Bigtable, MongoDB sharded collections) or diagnosing hot partitions, throttling on one key, expensive fan-out queries across all partitions, or multi-document writes that cannot be transactional because related items live in different partitions.
source: Microsoft Learn, "Partitioning and horizontal scaling in Azure Cosmos DB" and "Choose a partition key" (high cardinality, even distribution, query alignment, transactional batch scoped to one logical partition, hierarchical partition keys); AWS DynamoDB Developer Guide, "Best practices for designing and using partition keys effectively" and write sharding; Alex DeBrie, "The DynamoDB Book" (2020) — access-pattern-first design; Apache Cassandra documentation, data modeling; microsoft/skills azure-cosmos-db-py references/partitioning (MIT)
tags: [nosql, partition-key, data-modeling, hot-partition, multi-tenancy, query-design]
related: [design-data-model, design-vector-multitenancy, design-redis-key-schema, calculate-capacity-plan, design-caching-strategy, prevent-sql-injection]
---

# Design NoSQL Partition Key

Choose the partition key from your access patterns so most reads and every transactional write hit one partition, while load spreads evenly across many key values.

## Why This Is Best Practice

**Adopted by:** Azure Cosmos DB, DynamoDB, Cassandra, and Bigtable documentation all make the partition (row/shard) key the first and least reversible modeling decision, and all list the same criteria — high cardinality, even distribution, and alignment with the dominant queries.
**Impact:** The key sets throughput ceilings (each physical partition has a fixed share), query cost (single-partition lookups vs fan-out to every partition), and the transaction boundary (Cosmos transactional batch and DynamoDB item collections are scoped to one partition key). A wrong key shows up as throttling on a hot value, slow cross-partition queries, or sagas where a simple batch should have worked.
**Why best:** In most of these stores the key cannot be changed in place — fixing it means migrating data to a new container/table. Deriving it from written access patterns up front is far cheaper than repartitioning under load.

Sources: learn.microsoft.com Cosmos DB partitioning; docs.aws.amazon.com DynamoDB partition key best practices; DeBrie, *The DynamoDB Book* (2020)

## Steps

### 1. Write down the access patterns first

List every read and write with its filter, frequency, and latency need: "get project by id within a workspace", "list projects in a workspace", "find user by email", "move project to another workspace". Mark which writes must be atomic together.

### 2. Generate candidate keys from the dominant filter

The attribute that appears in the most frequent queries — often the tenant, workspace, user, or device id — is the leading candidate. Natural parent ids beat synthetic ones.

### 3. Score each candidate on three criteria

- **Cardinality:** many distinct values (thousands or more), growing with the data.
- **Distribution:** no single value takes a large share of storage or request rate; check the largest tenant/customer, not the average.
- **Query alignment:** the high-frequency queries include the key, so they are single-partition.

Also check the per-logical-partition size limit of your store (Cosmos DB caps a logical partition's storage) against the largest expected value.

### 4. Pick a strategy per entity type

- **Self-partitioned:** the entity's own id (e.g. a workspace document partitioned by `workspaceId`) — point reads by id are cheap.
- **Parent-scoped:** children partitioned by the parent id (projects by `workspaceId`) — "list children" is single-partition and children can be written in one transaction.
- **Composite / hierarchical:** `tenantId` + `userId` (Cosmos hierarchical keys, DynamoDB partition+sort key) when one tenant would exceed partition limits.
- **Write-sharded:** append a bounded suffix (`date#0..N`) for append-heavy keys like time buckets, and fan in on read.
- **Lookup items or secondary index:** for rare queries on another attribute (user by email), maintain an index or a small lookup document rather than choosing a key that hurts the main paths. Avoid a single constant key like `"global"` for anything with real volume.

### 5. Plan the cross-partition cases explicitly

For each access pattern that does not include the key, decide: accept a fan-out query (rare, admin-only), add a secondary/global index, or denormalize into a second container keyed differently. Every cross-partition query should be a conscious, documented choice.

### 6. Design moves and multi-item writes

Changing an item's partition key value is a delete plus insert. If related items must change atomically, they must share a key; if they cannot, use a saga with compensation and idempotent steps.

### 7. Enforce partition-scoped authorization

Derive the partition key from the authenticated principal's scope (tenant/workspace membership), not from a raw client parameter, and always pass it explicitly on reads. Use parameterized queries, never string-built ones.

### 8. Validate with realistic data before launch

Load a production-shaped dataset including the largest tenant, run the access patterns, and inspect per-partition metrics and request-unit/capacity cost. Re-check when a new access pattern is added.

## Rules

- Access patterns before keys; keys before code.
- High cardinality and even distribution are both required — one without the other fails.
- Items that must be written atomically share a partition key.
- Cross-partition queries are exceptions with a documented reason.
- Never use a low-cardinality value (status, type, boolean, a constant) as the sole key for a growing dataset.
- The partition key comes from authorization context, not from untrusted input.

## Examples

**Workspace SaaS on Cosmos DB:** `workspaces` keyed by `/id`; `projects` and `tasks` keyed by `/workspaceId`, so a project and its tasks can be updated in one transactional batch and "list projects" is single-partition. Users are looked up by email through a small `emailLookup` document keyed by `/email` instead of a `"global"` partition holding every user.

**IoT telemetry on DynamoDB:** key `deviceId#yyyy-mm-dd` with timestamp as sort key spreads writes across devices and days; a dashboard showing "all devices for the last hour" reads from a pre-aggregated table instead of scanning every partition.

**Large-tenant skew:** one enterprise customer generated most traffic on `/tenantId`; moving to hierarchical `/tenantId/userId` spread its load across physical partitions while keeping tenant-scoped queries efficient.

## Common Mistakes

- Choosing `createdAt` or another monotonically increasing value — all new writes hit the newest partition.
- Partitioning by `type` or `status` (a handful of values).
- Putting all low-volume reference data in a single constant partition that later becomes hot.
- Picking the key from the entity's id by habit when every query filters by parent.
- Assuming batch/transactions work across partition keys.
- Letting the client supply the partition key without checking the caller may access it.

## When NOT to Use

- Relational databases with a single primary node — use `design-data-model` and indexing instead.
- Small datasets that fit comfortably in one partition with no growth path; a sensible default key is enough.
- Stores that manage distribution automatically with no user-visible key (most key-value caches) — focus on key naming instead.
