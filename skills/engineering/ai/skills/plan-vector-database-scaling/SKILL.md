---
name: plan-vector-database-scaling
description: Use when a vector database is outgrowing its current deployment — data no longer fits a node, QPS can't keep up, p99 latency rises, old data piles up, or someone asks whether to scale up or out, how many shards and replicas to run, or how to expire time-bounded vectors.
source: Qdrant documentation (Distributed deployment — sharding, replication, resharding; Optimize — minimizing latency vs maximizing throughput; Time-based sharding tutorial; Collection aliases); Milvus documentation (Scaling, partitions); Kleppmann, "Designing Data-Intensive Applications" (2017) ch. 5–6 (replication, partitioning); qdrant/skills qdrant-scaling (Apache-2.0)
tags: [vector-database, scaling, sharding, replication, latency, throughput]
related: [calculate-vector-database-capacity, design-vector-multitenancy, optimize-vector-memory-with-quantization, diagnose-slow-vector-search, apply-shared-nothing-architecture]
---

# Plan Vector Database Scaling

Identify which dimension is actually limiting — data volume, query throughput, or single-query latency — apply the cheapest fix for that dimension (memory tuning and vertical scaling first), and only then add nodes with a shard and replica layout chosen for future growth; for time-bounded data, rotate by time instead of deleting point by point.

## Why This Is Best Practice

**Adopted by:** Vector databases (Qdrant, Milvus, Weaviate, Elasticsearch) document the same levers: replicas for read throughput, shards for data volume, segment layout for latency vs throughput, and time-based shard or index rotation (as in Elasticsearch index lifecycle management) for expiring data. Kleppmann's treatment of replication and partitioning frames the general trade-offs.
**Impact:** Replicas add throughput but not single-query speed; shards add capacity but add fan-out per query; resharding later moves large amounts of data. Choosing the wrong lever costs money without fixing the symptom, and a shard count that doesn't divide node counts creates permanent imbalance.
**Why best:** Horizontal scaling adds permanent operational complexity. Exhausting vertical and configuration options first, and over-provisioning shard count once, avoids both premature distribution and painful resharding.

Sources: Qdrant docs — Distributed deployment, Optimize, Time-based sharding; Milvus docs; Kleppmann, *Designing Data-Intensive Applications* (2017); qdrant/skills

## Steps

### 1. Name the limiting dimension

| Symptom | Dimension |
|---|---|
| Data or memory doesn't fit, resident memory > ~80% | Data volume |
| CPU saturated at target QPS, latency fine at low load | Throughput |
| One query slow even when idle, p99 high at flat traffic | Latency |
Check optimizer/indexing state and memory pressure first — they mimic all three.

### 2. Tune before buying

- Volume: quantization with originals on disk, payload on disk, smaller datatypes (see `optimize-vector-memory-with-quantization`).
- Throughput: fewer, larger segments; batch query APIs; gRPC over REST; quantized vectors in RAM; cap background indexing CPU.
- Latency: more segments (≈ one per core) so one query parallelizes; keep graph and quantized vectors in RAM; lower `ef` within recall target; local NVMe.
Latency and throughput tuning pull segment layout in opposite directions — choose a priority per collection.

### 3. Scale vertically next

Add RAM/CPU/faster disk until near the largest practical node size; keep a size step in reserve for recovery and batch operations. Never scale RAM down without a load test — evicting the working set can degrade latency for a long time.

### 4. Go horizontal with a growth-ready layout

- Production baseline: ≥ 3 nodes, replication factor ≥ 2 (survive one node loss, zero-downtime rolling changes).
- Shard count a multiple of node count, with ≥ 2 shards per node so nodes can be added without resharding (a highly divisible count like 12 eases growth).
- Throughput-bound: add replicas and load-balance requests across all nodes.
- Volume- or IOPS-bound: add nodes and rebalance shards.
- Resharding is expensive — prefer over-provisioned shards or migration to a new collection via alias.

### 5. Handle time-bounded data by rotation

When only recent data matters (feeds, logs, tickets): one shard key or collection per period, write to the current one, query the window, and drop whole periods past retention. Pre-create the next period before rollover. Use filter-and-delete only for low-volume continuous expiry; mass point deletes leave tombstones and fragment segments.

### 6. Keep tenant-scoped data local

If every query is per tenant, use tenant partitioning and custom sharding rather than global scaling (see `design-vector-multitenancy`).

### 7. Verify with load tests and monitoring

Load test at target QPS and data size after each change; watch latency percentiles, resident memory, disk IOPS, and replication health.

## Rules

- Identify volume vs throughput vs latency before acting.
- Configuration and vertical scaling before horizontal.
- Replicas for throughput; shards for volume; neither fixes single-query latency.
- Shard count divisible by node count, sized for growth.
- Production: ≥ 3 nodes and replication ≥ 2.
- Rotate time-bounded data by period; don't mass-delete points.

## Examples

**QPS wall.** CPU pegged at 800 QPS; p50 fine at low load. Switched to 2 large segments, enabled batch queries, then added replicas behind a load balancer — reached 2,400 QPS without resharding.

**News search, 90-day relevance.** Daily point deletes caused fragmentation and latency spikes. Moved to weekly shard keys; dropping an expired week is a metadata operation, and queries target the last 13 weeks.

## Common Mistakes

- **Adding replicas to fix slow single queries.**
- **Shard count 5 on 3 nodes** — permanently uneven.
- **Replication factor 1 in production** — any node restart is downtime.
- **Scaling down RAM to save cost without testing.**
- **Treating a slow, large-`limit` query as a QPS problem** — reduce returned payload and page instead.

## When NOT to Use

- Initial sizing before anything is deployed — use `calculate-vector-database-capacity`.
- Relevance problems — use `diagnose-vector-search-quality`.
- Fully managed serverless vector services where scaling is automatic.
