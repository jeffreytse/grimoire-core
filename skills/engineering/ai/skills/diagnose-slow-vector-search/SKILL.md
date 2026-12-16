---
name: diagnose-slow-vector-search
description: Use when vector database queries become slow, latency spikes, throughput drops, memory looks too high, ingestion or indexing seems stuck, or search is slow right after a bulk upload — and when setting up the metrics and alerts for a production vector database.
source: Qdrant documentation (Monitoring and node metrics, Slow request log, Optimizer and optimization monitoring, Memory usage, Search speed optimization, Bulk upload); Milvus documentation (Monitoring, segment and index building); Brendan Gregg, USE method (2012); Google SRE, "Site Reliability Engineering" (2016) — four golden signals; qdrant/skills qdrant-monitoring and qdrant-performance-optimization (Apache-2.0)
tags: [vector-database, performance-debugging, monitoring, latency, memory, indexing]
related: [plan-vector-database-scaling, configure-hnsw-vector-index, optimize-vector-memory-with-quantization, design-application-observability, write-sre-runbook]
---

# Diagnose Slow Vector Search

Check background indexing and segment state first, then memory pressure, then per-request cost (filters, payload size, result size, search parameters) — because most vector database slowdowns come from optimizers competing for resources or a working set that no longer fits in RAM, not from the query itself.

## Why This Is Best Practice

**Adopted by:** Vector database operations guides (Qdrant, Milvus) direct operators to optimizer/indexing status, segment counts, resident memory, and slow-request logs before tuning queries; the USE method and SRE golden signals give the general structure (utilization, saturation, errors; latency, traffic).
**Impact:** Vector databases index asynchronously: freshly written data sits in small unindexed segments searched by brute force until background optimization builds the graph, so search right after a bulk load is slower by design. When resident memory exceeds RAM, page-cache eviction causes sustained latency collapse that looks like a query problem.
**Why best:** Tuning `ef` or adding replicas while the optimizer is still merging segments, or while memory is thrashing, changes nothing — or triggers cascading re-optimizations. A fixed triage order finds the real cause quickly.

Sources: Qdrant docs — Monitoring, Slow request log, Optimizer, Memory usage; Milvus docs — Monitoring; Gregg, "The USE Method" (2012); Beyer et al., *Site Reliability Engineering* (2016); qdrant/skills

## Steps

### 1. Check indexing and optimizer state

Is collection/index status still building (e.g. "yellow")? How many segments, and how many points are indexed vs total? After a bulk load, wait for optimization to finish before judging performance. Don't change collection or optimizer config while it is running — it can restart work.

### 2. Check memory pressure

Compare resident (anonymous) memory to RAM — page cache filling RAM is normal; resident memory near the limit, or rising major page faults, is not. A query that is much faster on the second run points to a working set that no longer fits. Fix with quantized vectors pinned in RAM, originals on disk, or more RAM.

### 3. Find the slow requests

Use the engine's slow-request log and latency histograms (percentiles, per collection), not averages. Identify whether slowness is universal or specific to some queries.

### 4. Decompose a slow query

- Re-run without returning payload and vectors — if much faster, return fewer fields.
- Remove filters one at a time — a big gap means a missing or post-build payload index.
- Reduce `limit` — large result sets cost scoring, merging, and payload hydration.
- Lower `ef` within the recall target.
- Query only indexed data (if supported) — if much faster, unindexed segments are the cause.

### 5. Check ingestion if writes are slow

Batch upserts (tens to hundreds of points per request) with a few parallel streams; never one point per request. Create payload indexes before bulk upload. Cap optimizer CPU if indexing starves queries.

### 6. Check the platform

Disk type and IOPS (network-attached disks hurt on-disk vectors), CPU steal, network between nodes, and node health/replication status.

### 7. Monitor continuously

Scrape the metrics endpoint; alert at minimum on optimizer errors, node not ready, replication below target, disk > ~80%, resident memory (not page cache) approaching limits, and p99 latency vs SLO. Add liveness/readiness probes.

## Rules

- Optimizer/indexing state before anything else.
- Resident memory, not page cache, signals memory trouble.
- Percentiles from histograms, not averages.
- Change one variable at a time; never reconfigure mid-optimization.
- Payload indexes before bulk loads; batched uploads only.

## Examples

**"Search got 10x slower after import."** Collection status was still building; most points sat in unindexed segments. Waited for optimization to finish; latency returned to baseline. Next import set a lower optimizer CPU budget during business hours.

**Filtered queries slow.** Unfiltered p95 20 ms, filtered 600 ms. The `customer_id` index had been added after the graph build; re-optimization created filter-aware links and filtered p95 dropped to 30 ms.

## Common Mistakes

- **Tuning search parameters during a bulk load.**
- **Calling a full page cache a memory leak.**
- **Alerting on total memory** including page cache — permanent false alarms.
- **Adding replicas for one slow query** — replicas add throughput, not per-query speed.
- **Uploading one point per request.**

## When NOT to Use

- Results are fast but wrong — use `diagnose-vector-search-quality`.
- Planning capacity for growth — use `plan-vector-database-scaling`.
- Fully managed serverless offerings where internals aren't visible — use provider metrics and support.
