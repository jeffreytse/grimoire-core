---
name: configure-hnsw-vector-index
description: Use when creating or tuning a vector index in a vector database (Qdrant, Milvus, Redis, pgvector, Weaviate, OpenSearch) — choosing flat versus HNSW versus IVF or disk-based indexes, setting m, ef_construction, and search-time ef, setting up payload or metadata indexes for filtered search, or when approximate search recall or latency is off target.
source: Malkov & Yashunin, "Efficient and Robust Approximate Nearest Neighbor Search Using Hierarchical Navigable Small World Graphs" (IEEE TPAMI, 2020); Aumüller, Bernhardsson & Faithfull, "ANN-Benchmarks" (Information Systems, 2020); Faiss wiki "Guidelines to choose an index"; Subramanya et al., "DiskANN" (NeurIPS 2019); Patel et al., "ACORN" (SIGMOD 2024); Qdrant, Milvus, and Redis vector index documentation; qdrant/skills, zilliztech/milvus-skill, redis/agent-skills redis-search (Apache-2.0, MIT)
tags: [vector-search, hnsw, ann-index, recall, filtered-search, vector-database]
related: [optimize-vector-memory-with-quantization, diagnose-vector-search-quality, diagnose-slow-vector-search, design-rag-pipeline, calculate-vector-database-capacity]
---

# Configure HNSW Vector Index

Pick the vector index type from dataset size and memory budget, set HNSW build parameters once for the recall ceiling you need, tune search-time `ef` against measured recall versus exact search, and create metadata indexes before the graph is built so filtered queries stay fast and accurate.

## Why This Is Best Practice

**Adopted by:** HNSW is the default or primary ANN index in Qdrant, Milvus, Weaviate, Redis, pgvector, Elasticsearch/OpenSearch, and Lucene; ANN-Benchmarks consistently places graph-based indexes on the best recall/throughput frontier for in-memory search. Faiss documents flat, IVF, and HNSW selection by size and memory.
**Impact:** Approximate search trades recall for speed, and the trade is controlled by a few parameters. Untuned, a system can silently return results that brute force would rank much higher — users see "irrelevant results" that are actually index misses. Filtered search without payload indexes can either scan everything or break graph connectivity.
**Why best:** Copying parameters from a blog post ignores your dimensions, data distribution, and latency budget. Measuring recall against exact search on your own queries is the only way to know what the index is giving up.

Sources: Malkov & Yashunin (TPAMI 2020); ANN-Benchmarks (2020); Faiss wiki; DiskANN (NeurIPS 2019); ACORN (SIGMOD 2024); Qdrant/Milvus/Redis docs; qdrant/skills; zilliztech/milvus-skill; redis/agent-skills

## Steps

### 1. Choose the index type

| Situation | Index |
|---|---|
| Up to roughly tens of thousands of vectors, or exact results required (evaluation baselines) | Flat / brute force |
| General production, fits in RAM | HNSW |
| Very large, memory-constrained, tolerant of training step | IVF (+PQ/SQ) |
| Larger than RAM, fast local SSD | Disk-based graph (DiskANN-style) or HNSW with quantized vectors in RAM |
Managed "auto" indexes are a reasonable start; verify recall anyway.

### 2. Pick the distance metric from the embedding model

Use the metric the model was trained for (usually cosine or dot product on normalized vectors). Mismatched metrics silently degrade quality.

### 3. Set build-time parameters

- `m` (links per node): defaults around 16 work for most; raise (e.g. 32+) for high-dimensional data or very high recall targets, at a memory and build-time cost.
- `ef_construction`: 100–200 is typical; higher improves graph quality and slows builds.
These are fixed at build time — changing them means rebuilding.

### 4. Create metadata indexes before building the graph

Index every field used in filters (tenant, category, date) at collection creation. Engines such as Qdrant add filter-aware graph links only for fields indexed before the HNSW build; adding an index later requires re-optimization. Index only fields actually filtered on.

### 5. Measure recall against exact search

Take a sample of real queries; run each with exact/brute-force search and with ANN; compute recall@k as the overlap. Target a recall level agreed with the product (often 95%+), measured on filtered queries too.

### 6. Tune search-time ef

Increase `ef` (or `ef_runtime`, `ef_search`) while recall is still climbing; stop at the lowest value meeting the target within the latency budget. `ef` must be ≥ k. If max reasonable `ef` can't reach target, revisit `m`/`ef_construction`.

### 7. Handle restrictive filters

When filters keep a tiny fraction of points, graph traversal can starve. Use the engine's filter strategy: pre-filter to brute force for very selective filters, filter-aware graph links, or ACORN-style traversal; verify recall on those queries specifically.

### 8. Bulk load, then build

For large initial loads, defer or relax indexing until data is loaded, then let the index build once; search during an incomplete build may fall back to brute force by design.

## Rules

- Index type follows size and memory, not fashion.
- Metric matches the embedding model.
- Filter fields are indexed before the graph is built.
- Recall is measured against exact search on real queries, including filtered ones.
- Tune `ef` first; rebuild with new `m`/`ef_construction` only when `ef` can't reach target.

## Examples

**RAG over 3M chunks.** HNSW with `m=16`, `ef_construction=128`, tenant and `doc_type` payload indexes created before upload. Recall@10 vs exact was 0.91 at `ef=64`; 0.97 at `ef=128` with p95 under budget — shipped at 128.

**Filtered search regression.** Category filter added months after launch; filtered queries returned few results. Index was created after the HNSW build, so no filter-aware links existed. Triggered re-optimization; filtered recall@10 recovered.

## Common Mistakes

- **Flat index on millions of vectors** — every query is a full scan.
- **`ef` lower than `k`** — guaranteed poor recall.
- **Blaming the embedding model without an exact-search comparison.**
- **Indexing every metadata field** — wastes memory and slows builds.
- **Benchmarking during an unfinished index build.**

## When NOT to Use

- Exact search also returns poor results — the problem is the model or pipeline; use `diagnose-vector-search-quality`.
- Memory reduction is the goal — use `optimize-vector-memory-with-quantization`.
- Tiny collections where brute force is fast enough.
