---
name: calculate-vector-database-capacity
description: Use when sizing a vector database deployment before provisioning — estimating RAM, disk, nodes, shards, and replicas for a given number of vectors, dimensions, payload, and query load — or when someone sizes it as points × dimensions × 4 bytes and is about to buy hardware on that basis.
source: Qdrant documentation (Capacity planning — calculating RAM and disk size, node count, shard count; Memory tiers); Milvus sizing tool documentation; Malkov & Yashunin, HNSW (IEEE TPAMI, 2020) — graph memory per link; Beyer et al., "Site Reliability Engineering" (Google, 2016) — capacity planning practice; qdrant/skills qdrant-sizing (Apache-2.0)
tags: [capacity-planning, vector-database, sizing, memory, infrastructure, embeddings]
related: [calculate-capacity-plan, optimize-vector-memory-with-quantization, plan-vector-database-scaling, run-load-test, configure-hnsw-vector-index]
---

# Calculate Vector Database Capacity

Size RAM and disk component by component — vectors, quantized copies, graph index, payload and payload indexes, ID mapping — multiplied by replication and projected growth, decide which components must be RAM-resident, add headroom, and derive CPU from a load test rather than a rule of thumb.

## Why This Is Best Practice

**Adopted by:** Vector database vendors (Qdrant, Milvus/Zilliz, Pinecone, Weaviate) publish component-based capacity formulas and sizing calculators; general capacity planning practice (Google SRE) sizes for projected demand plus headroom and validates with load tests.
**Impact:** Raw float32 vectors are only part of the footprint; the HNSW graph adds per-point link storage, quantization adds a copy, payload indexes and replicas multiply the total. Under-sizing pushes the working set out of RAM, where latency degrades sharply; over-sizing wastes the largest line item in the bill.
**Why best:** `points × dims × 4` is easy and wrong. A component model makes each assumption explicit and lets you test the cost of choices (quantization, on-disk originals, replication) before committing.

Sources: Qdrant docs — Capacity planning, Memory tiers; Milvus sizing docs; Malkov & Yashunin (2020); Beyer et al., *Site Reliability Engineering* (2016); qdrant/skills

## Steps

### 1. Collect workload requirements

Points now and in ~12 months; dimensions per named vector; payload bytes per point; filtered fields; peak query QPS and ingest rate; latency target (p95/p99); recall target; availability requirement (replication factor). State assumptions explicitly for unknowns.

### 2. Compute each component

Per point, then × projected points × replication factor:
- Original vectors: dims × bytes per value (4 for float32, 2 for float16).
- Quantized copy (if used): e.g. ~dims bytes for int8, ~dims/8 for binary.
- Graph index: grows with `m` (links per node) — use the engine's formula.
- Sparse vectors and their inverted index, if any.
- Payload storage and each payload index (index only filtered fields).
- ID tracker / mapping structures.
Use the engine's current documentation for formulas; they change between versions.

### 3. Decide RAM-resident vs disk

Typical latency-oriented layout: graph, payload indexes, and quantized vectors in RAM; originals and payload on disk. For tenant-partitioned workloads where only a subset is active, size RAM from the active subset. With vectors on disk, less RAM means more disk reads and higher latency — confirm with a test.

### 4. Add headroom

Add roughly 20% on top of RAM (page cache, runtime, temporary optimizer segment loads) and on top of disk (WAL, snapshots, temporary segments). Never plan at 100% of the estimate.

### 5. Derive node and shard counts

Node count = RAM total ÷ usable RAM per node, rounded up, then checked against throughput and fault tolerance (≥ 3 nodes with replication factor ≥ 2 for production HA). Choose a shard count that's a multiple of node count and leaves room to grow (e.g. ≥ 2 shards per node, or a highly divisible number such as 12).

### 6. Get CPU from a load test

There is no reliable cores-per-QPS formula: it depends on dimensions, filters, quantization, and `ef`. Load test representative queries at target QPS on candidate hardware and size cores from measured utilization.

### 7. Validate before committing

Load a representative sample, measure actual per-component memory and recall with the chosen compression, and compare with the estimate. Cross-check with the vendor's sizing calculator.

## Rules

- Never size from `points × dims × 4` alone.
- Multiply by replication factor and 12-month growth.
- Quantization adds a copy unless originals move to disk.
- ~20% headroom on RAM and disk.
- CPU comes from a load test, not a quoted number.
- Validate with representative data before buying.

## Examples

**50M × 768-dim, replication 2.** Originals float32 ≈ 154 GB per copy → disk. int8 quantized ≈ 38 GB per copy pinned in RAM, plus graph and payload indexes from the engine's formulas, × 2 replicas, + 20% headroom → RAM total drove a 3-node cluster with 6 shards; CPU sized after a 1,500-QPS load test.

**Avoided over-buy.** Initial estimate of 600 GB RAM assumed all float32 vectors resident ×3 replicas. Moving originals to NVMe with scalar quantization in RAM, validated for recall, cut RAM need to about a third.

## Common Mistakes

- **Ignoring replication** in the total.
- **Sizing for today's point count.**
- **Counting quantization as replacing originals.**
- **Quoting "16 cores per node"** without a load test.
- **Shard counts not divisible by node count** — uneven distribution.

## When NOT to Use

- Prototypes on a single small node.
- Fully serverless vector services that bill by usage and hide hardware — estimate cost instead.
- Diagnosing current memory problems — use `optimize-vector-memory-with-quantization` or `diagnose-slow-vector-search`.
