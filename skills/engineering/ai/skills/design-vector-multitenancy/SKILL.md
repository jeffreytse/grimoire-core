---
name: design-vector-multitenancy
description: Use when a vector search or RAG product serves many customers, users, or workspaces from one vector database and you must decide between one shared collection with a tenant filter, dedicated shards for large tenants, or a collection per tenant — or when per-tenant collections are multiplying, big tenants slow everyone down, or keyword scores look skewed across tenants.
source: Qdrant documentation (Multitenancy — partition by payload, is_tenant index, tiered multitenancy, per-tenant scoring statistics; User-defined sharding); Milvus documentation (Multi-tenancy strategies — partition key); Weaviate documentation (Multi-tenancy); AWS SaaS Lens, Well-Architected Framework — silo, pool, and bridge tenant isolation models; qdrant/skills qdrant-multitenancy and tenant-scaling (Apache-2.0)
tags: [multi-tenancy, vector-database, saas, data-isolation, sharding, rag]
related: [design-kubernetes-multi-tenancy, apply-authorization-control, plan-vector-database-scaling, configure-hnsw-vector-index, design-rag-system]
---

# Design Vector Multitenancy

Default to one shared collection partitioned by an indexed tenant key with a mandatory tenant filter on every query, promote unusually large tenants to dedicated shards, and reserve separate collections for tenants that genuinely need different schemas or legally separate storage.

## Why This Is Best Practice

**Adopted by:** Qdrant (payload partitioning with `is_tenant` indexes and tiered multitenancy), Milvus (partition-key multitenancy), and Weaviate (native tenant shards) all document shared-collection designs as the scalable default; the AWS SaaS Lens describes the same silo/pool/bridge trade-off for SaaS data.
**Impact:** Each collection carries fixed overhead (memory, file handles, cluster metadata, its own index), so collection-per-tenant stops scaling well before thousands of tenants and wastes resources on tiny tenants. Meanwhile, a single huge tenant in a shared pool becomes a noisy neighbor that forces the whole cluster to scale.
**Why best:** The pool model with a tenant-aware index gives each query tenant-local performance at shared cost; the bridge (tiered) model handles skewed size distributions; silos are kept for compliance cases — matching isolation cost to actual need.

Sources: Qdrant docs — Multitenancy, User-defined sharding; Milvus docs — Multi-tenancy; Weaviate docs — Multi-tenancy; AWS SaaS Lens; qdrant/skills

## Steps

### 1. Profile tenants

Count tenants now and in a year, and their size distribution (points per tenant). Note which tenants need different embedding models or schemas, and any data-residency or per-tenant-encryption obligations.

### 2. Choose the isolation model

| Profile | Model |
|---|---|
| Many similar, modest tenants | Shared collection + indexed tenant key (pool) |
| A few large tenants plus a long tail | Shared collection with dedicated shards for large tenants (tiered / bridge) |
| Very many tenants across many nodes | Custom sharding by tenant hash so a tenant's queries hit one shard |
| Different embedding models/schemas per tenant, or legal separation / per-tenant keys | Separate collections (silo) — few of them |
| Data residency by region | Shard key by region, nodes placed in region |

"Tenants must not see each other's data" alone does not require silos — it requires enforced filtering.

### 3. Index the tenant key for locality

Create the tenant field index before loading data, using the engine's tenant-optimized option (e.g. Qdrant `is_tenant=true`, Milvus partition key) so each tenant's vectors are stored together.

### 4. Enforce the tenant filter outside the caller's control

Inject the tenant condition server-side from the authenticated identity (API layer or query middleware), never from a client-supplied parameter. Test that a query without the filter is rejected. The filter is one layer of authorization, not the whole security model.

### 5. Tune indexing for tenant-scoped queries

If nearly all queries are tenant-filtered and global index builds are the bottleneck, build per-tenant graphs instead of one global graph (e.g. Qdrant `payload_m` > 0 with `m = 0`) — but only if cross-tenant queries are rare, and decide at creation because changing it forces reindexing.

### 6. Scope lexical statistics per tenant

For BM25/sparse retrieval, corpus statistics (IDF) computed across all tenants distort scores for tenants with different vocabularies; use per-tenant statistics where the engine supports them.

### 7. Plan promotion and growth

Decide the size threshold for promoting a tenant to a dedicated shard and rehearse the move. If dedicated shards might ever be needed, create the collection with custom sharding up front — sharding method is often fixed at creation.

## Rules

- Shared collection with an indexed tenant key is the default.
- Every query carries a tenant filter injected from authenticated identity.
- Separate collections only for different schemas/models or compliance.
- Large tenants get dedicated shards, not their own cluster by default.
- Per-tenant scoring statistics for lexical retrieval.

## Examples

**B2B RAG with 8,000 workspaces.** Originally one collection per workspace; cluster metadata and memory overhead grew until collection creation slowed. Migrated to one collection with an `is_tenant` index on `workspace_id`; API middleware injects the filter; three enterprise tenants were later moved to dedicated shards.

**Healthcare with residency.** Two regions (CA, DE) as shard keys placed on in-region nodes, plus a tenant key within each region.

## Common Mistakes

- **Collection per tenant for thousands of tenants.**
- **Tenant ID taken from the request body** — one forged parameter leaks data.
- **Tenant field indexed after bulk load** — no locality, slow filtered search.
- **Disabling the global graph** while admin or analytics queries still search across tenants.
- **Auto-sharded collection when tiering will be needed** — requires a full migration later.

## When NOT to Use

- Single-tenant deployments.
- Tenants whose data must never share infrastructure (dedicated clusters required by contract).
- Kubernetes workload isolation — see `design-kubernetes-multi-tenancy`.
