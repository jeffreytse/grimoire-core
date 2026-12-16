---
name: optimize-vector-memory-with-quantization
description: Use when a vector database uses too much RAM, nodes run out of memory, the working set no longer fits and search slows from disk reads, or when deciding between scalar, binary, or product quantization, lower-precision datatypes, Matryoshka dimension reduction, and which vector structures to keep in RAM versus on disk.
source: Jégou, Douze & Schmid, "Product Quantization for Nearest Neighbor Search" (IEEE TPAMI, 2011); Kusupati et al., "Matryoshka Representation Learning" (NeurIPS 2022); Qdrant documentation (Quantization, Memory tiers, Capacity planning); Faiss wiki (index factory, quantizers); Milvus documentation (IVF_SQ8, IVF_PQ, DiskANN); qdrant/skills qdrant-performance-optimization (Apache-2.0)
tags: [vector-search, quantization, memory-optimization, embeddings, rescoring, vector-database]
related: [configure-hnsw-vector-index, calculate-vector-database-capacity, diagnose-vector-search-quality, diagnose-slow-vector-search, plan-vector-database-scaling]
---

# Optimize Vector Memory with Quantization

Keep a compressed copy of vectors in RAM for candidate search, leave full-precision vectors on disk for rescoring, and accept a compression level only after measuring recall against a full-precision baseline on your own queries.

## Why This Is Best Practice

**Adopted by:** Scalar, binary, and product quantization are built into Qdrant, Milvus, Weaviate, Elasticsearch/OpenSearch, Faiss, and pgvector (halfvec/bit types); Matryoshka-trained embedding models (e.g. OpenAI `text-embedding-3` with its `dimensions` parameter) are offered by major providers to shrink vectors.
**Impact:** Raw float32 vectors cost 4 bytes per dimension; int8 scalar quantization cuts the in-RAM copy roughly 4x and binary quantization roughly 32x. When the hot working set fits in RAM, search avoids disk reads; when it doesn't, latency degrades sharply as the OS page cache thrashes.
**Why best:** Buying more RAM is linear cost; quantization with oversampling and rescoring often keeps recall close to full precision at a fraction of memory. Applying it blindly, though, can silently drop recall — hence measure-then-commit.

Sources: Jégou et al. (TPAMI 2011); Kusupati et al. (NeurIPS 2022); Qdrant docs — Quantization, Memory tiers; Faiss wiki; Milvus docs; qdrant/skills

## Steps

### 1. Measure where memory goes

Break usage down per component: original vectors, quantized vectors, graph index, payload/metadata indexes, ID mapping. Distinguish resident (anonymous) memory from OS page cache — page cache filling RAM is normal; resident memory near the limit is the problem.

### 2. Establish a baseline

Record recall@k (vs exact float32 search), p95 latency, and memory on a representative query set before changing anything.

### 3. Choose a compression method

| Method | Approx. RAM vs float32 | Notes |
|---|---|---|
| float16 / bfloat16 datatype | 1/2 | Usually minimal quality loss |
| Scalar (int8) quantization | 1/4 | Safe default for most embeddings |
| Product quantization | configurable, high | Needs training; larger recall loss; good for huge corpora |
| Binary (1-bit) quantization | 1/32 | Only for models that tolerate it (typically high-dimensional); requires rescoring |
| Matryoshka truncation | proportional to dims kept | Only for MRL-trained models; can combine with the above |

### 4. Place structures in the right memory tier

Keep quantized vectors and the graph index in RAM; move original full-precision vectors and large payloads to disk (mmap) for rescoring. Putting the graph itself on disk is for cold or low-QPS data on fast local NVMe.

### 5. Recover recall with oversampling and rescoring

Retrieve more candidates with the compressed vectors (oversampling factor, e.g. 2–4x for binary) and rescore them with full-precision vectors from disk. Tune oversampling on your queries.

### 6. Re-measure and decide

Compare recall@k, latency, and memory against the baseline on held-out queries, including filtered queries. Accept the configuration only if recall meets the agreed target. Do not quote a generic recall-loss percentage — it depends on model, dimensions, and data.

### 7. Leave headroom

Keep resident memory well below the node limit (commonly ~20% headroom) for optimizer merges and segment rebuilds, which temporarily load segments into RAM.

## Rules

- Measure the baseline before compressing; measure again after.
- Compressed vectors in RAM, originals on disk for rescoring.
- Binary quantization never without rescoring.
- Match the method to the model (binary for models that tolerate it; truncation only for MRL models).
- Remember quantization adds a copy; RAM drops only when originals move to disk.

## Examples

**20M × 1536-dim collection.** float32 originals ≈ 123 GB, too large for the node. Scalar int8 copy ≈ 31 GB pinned in RAM, originals mmapped on NVMe, oversampling 2x with rescoring. Recall@10 vs exact stayed within the agreed tolerance; p95 met target with a node half the size.

**Binary quantization rejected.** On a 384-dim model, binary quantization with 4x oversampling still missed the recall target; scalar quantization was chosen instead.

## Common Mistakes

- **Counting quantization as a replacement** for originals — total storage grows unless originals move to disk.
- **Quantized vectors left on disk** — every search reads from disk.
- **Binary quantization without rescoring** — severe quality loss.
- **Truncating dimensions of a non-Matryoshka model.**
- **Treating a full page cache as a memory leak.**

## When NOT to Use

- Small collections that comfortably fit in RAM with headroom.
- Recall-critical workloads where any loss is unacceptable and hardware budget allows full precision.
- Quality problems that exist with exact search — use `diagnose-vector-search-quality`.
