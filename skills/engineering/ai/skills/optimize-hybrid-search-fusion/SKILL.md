---
name: optimize-hybrid-search-fusion
description: Use when a retrieval system already combines (or is about to combine) dense vector search with lexical or sparse search, multiple embedded fields, or a reranker, and you must choose and tune the fusion method, candidate depths, weights, or reranking stage — or when hybrid search was added but relevance did not improve.
source: Cormack, Clarke & Büttcher, "Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning Methods" (SIGIR 2009); Carbonell & Goldstein, "The Use of MMR, Diversity-Based Reranking" (SIGIR 1998); Nogueira & Cho, "Passage Re-ranking with BERT" (2019); Qdrant documentation (Hybrid queries, RRF, DBSF, How to tune hybrid search, Candidate depth); Redis FT.HYBRID documentation; qdrant/skills hybrid-search and search-strategies, redis/agent-skills redis-search (Apache-2.0, MIT)
tags: [hybrid-search, rank-fusion, rrf, reranking, retrieval, vector-search]
related: [apply-bm25-ranking, diagnose-vector-search-quality, design-rag-pipeline, configure-hnsw-vector-index, write-eval-suite]
---

# Optimize Hybrid Search Fusion

Match each retrieval symptom to the right stage — lexical leg for missed keywords, reranker for good recall but poor ordering, MMR for redundancy — then tune fusion cheapest-first on labeled queries: confirm fusion beats each leg alone, compare rank-based and score-based fusion, settle candidate depth and the RRF constant, and only then weights.

## Why This Is Best Practice

**Adopted by:** Reciprocal Rank Fusion (Cormack et al., 2009) is the built-in hybrid fusion in Elasticsearch/OpenSearch, Qdrant, Weaviate, Redis (`FT.HYBRID`), and Azure AI Search; cross-encoder reranking after first-stage retrieval is the standard two-stage architecture in IR since BERT rerankers.
**Impact:** Lexical and dense retrievers fail on different queries (exact codes vs paraphrases), so fusion raises recall — but only if each leg returns enough candidates and the fusion doesn't let one badly scaled leg dominate. A reranker can only reorder what retrieval returned.
**Why best:** Adding hybrid search with guessed weights, or blending raw BM25 and cosine scores linearly, often makes results worse or no better. A fixed tuning order on labeled data avoids overfitting and wasted compute.

Sources: Cormack et al. (SIGIR 2009); Carbonell & Goldstein (SIGIR 1998); Nogueira & Cho (2019); Qdrant docs; Redis docs; qdrant/skills; redis/agent-skills

## Steps

### 1. Diagnose the symptom before adding stages

| Symptom | Stage to add or fix |
|---|---|
| Misses exact terms, IDs, codes, rare names | Lexical/sparse leg (BM25, SPLADE) |
| Right docs in top-100 but not top-10 | Reranker (cross-encoder or late interaction) |
| Top results near-duplicates | MMR / diversity, or grouping by document |
| Business signals (recency, popularity) should matter | Formula/score boosting after retrieval |
Verify the dense leg alone first (see `diagnose-vector-search-quality`); hybrid can mask a wrong model.

### 2. Make each leg sound on its own

Configure the lexical leg's tokenization, stemming, and stopwords for the corpus language; for chunk-level BM25 verify length statistics suit short texts. Per-tenant corpora may need per-tenant term statistics.

### 3. Size candidate depth per leg

Each leg's `limit` must exceed the final `k` — commonly 100–200 candidates per leg as a starting point — and must be larger still when chunks are later grouped to documents (roughly final documents × expected chunks per document). Test larger depths on labeled queries; stop when the metric plateaus.

### 4. Choose a fusion method by experiment

- **RRF** (rank-based) — robust default when scores are on different scales.
- **Distribution-based normalization then sum** (e.g. DBSF) — when raw score magnitudes carry information.
- **Linear weighted sum** — only after normalizing each leg's scores; never on raw BM25 + cosine.
Confirm fusion beats each single leg on your labels before keeping it.

### 5. Tune parameters in order

Settle the RRF constant `k` first, then per-leg weights at that `k` (a weight set is valid only for the `k` it was tuned with). Validate on held-out queries.

### 6. Add a reranker only if there is headroom

Compute the "oracle" score of your candidate pool (as if perfectly ordered). If today's ranking is already near it, a reranker can't help — fix recall instead. Otherwise rerank the top N candidates and measure the gain against added latency and cost.

### 7. Ship with a regression gate

Record the chosen configuration with its labeled-set metrics; re-run when models, tokenization, or corpus change.

## Rules

- Fix the dense leg before adding legs.
- Never linearly blend unnormalized scores from different retrievers.
- Candidate depth per leg well above final `k`.
- Tune RRF `k` before weights; weights are not guessed.
- Rerank only when the candidate pool's oracle score shows headroom.
- Every choice is validated on held-out labeled queries.

## Examples

**Part-number search.** Dense retrieval missed queries like "ZX-4410 gasket". Adding BM25 with RRF at default `k` raised recall@10 on 400 labeled queries from 0.71 to 0.86; per-leg weights tuned afterwards added a further small but significant gain.

**Hybrid made things worse.** A team summed raw BM25 scores (0–30) with cosine (0–1); BM25 dominated every query. Switching to RRF restored semantic matches.

## Common Mistakes

- **Per-leg limit equal to final `k`** — fusion has nothing to fuse.
- **Weights chosen by intuition.**
- **Reranking a pool that lacks the relevant documents.**
- **Using MMR by default** — it costs latency and lowers precision when redundancy isn't a problem.
- **Reordering only the final top-k client-side** by a business field instead of ranking a larger candidate pool.

## When NOT to Use

- The dense retriever alone hasn't been evaluated yet — start with `diagnose-vector-search-quality`.
- Pure keyword search needs — see `apply-bm25-ranking`.
- Very small corpora where brute-force reranking of everything is cheap.
