---
name: diagnose-vector-search-quality
description: Use when semantic or vector search returns irrelevant results, misses documents you know exist, or a RAG system retrieves the wrong chunks — and you need to tell whether the cause is the embedding model, chunking, the approximate index, quantization, filters, or candidate depth before changing anything.
source: Thakur et al., "BEIR — A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models" (NeurIPS Datasets & Benchmarks, 2021); Muennighoff et al., "MTEB — Massive Text Embedding Benchmark" (EACL 2023); Manning, Raghavan & Schütze, "Introduction to Information Retrieval" (2008) ch. 8; Smucker, Allan & Carterette, "A Comparison of Statistical Significance Tests for Information Retrieval Evaluation" (CIKM 2007); Qdrant documentation (Search evaluation, ANN recall); qdrant/skills qdrant-search-quality (Apache-2.0)
tags: [vector-search, retrieval-evaluation, recall, embeddings, rag, search-relevance]
related: [configure-hnsw-vector-index, optimize-hybrid-search-fusion, write-eval-suite, design-rag-pipeline, apply-bm25-ranking]
---

# Diagnose Vector Search Quality

Use two separate ground truths — labeled relevance judgments to measure whether results are right, and exact brute-force search to measure whether the approximate index finds what it should — to isolate the failing layer, then fix that layer and prove the gain is larger than measurement noise.

## Why This Is Best Practice

**Adopted by:** Information-retrieval evaluation with labeled query sets and metrics such as recall@k, MRR, and nDCG is the TREC/BEIR standard; MTEB is the common leaderboard for comparing embedding models; vector database vendors document ANN-vs-exact recall checks as the first index diagnostic.
**Impact:** Most "bad search" reports are not index problems — they come from a model ill-suited to the domain or language, poor chunking, or overly narrow candidate sets. Tuning HNSW when the model is wrong burns time; swapping models when the index is under-tuned does too.
**Why best:** Ad-hoc eyeballing of a few queries can't distinguish layers or detect regressions. A labeled set plus an exact-search comparison localizes the problem and turns every later change into a measurable experiment.

Sources: BEIR (2021); MTEB (2023); Manning et al., *Introduction to Information Retrieval* (2008); Smucker et al. (CIKM 2007); Qdrant docs; qdrant/skills

## Steps

### 1. Build a labeled query set

Collect real queries (logs, support tickets) with known relevant documents — human-labeled, log-derived (clicks, resolutions), or LLM-labeled then spot-checked. Pick the metric by usage: recall@k for RAG context, MRR/Hit@1 for single-answer, nDCG@k for ranked lists. Hold out part of the set for final validation.

### 2. Compare approximate with exact search

Run each query with ANN and with exact search; compute recall@k overlap.
- **Exact good, ANN bad** → index problem: tune `ef`, HNSW build params, quantization rescoring, filtered-search strategy (see `configure-hnsw-vector-index`).
- **Exact also bad** → model, data, or pipeline problem: continue.

### 3. Check model fit

The model must cover the corpus languages and domain (code, legal, biomedical), and its context window must fit the chunk length. Shortlist a few candidates (e.g. from MTEB for your task type and language) and score them on *your* labeled set — leaderboard rank doesn't transfer automatically. Use the same model for documents and queries, with the model's required query/document prefixes.

### 4. Check chunking and text preparation

Look for chunks split mid-sentence, chunks too long for the model (silently truncated), boilerplate dominating embeddings, and missing titles/headings as context. Fixing chunking often beats changing models.

### 5. Check filters and payload

Overly restrictive filters starve the candidate set; filters on unindexed fields can break filtered recall. Confirm metadata used for filtering is not being relied on for ranking — ranking text needs a lexical or vector retriever, not a filter.

### 6. Check candidate depth in multi-stage pipelines

A reranker or fusion step can't recover documents the first stage never returned. Measure recall at the first-stage depth (e.g. top-100); if relevant docs are missing there, increase depth or fix retrieval before adding reranking.

### 7. Validate the fix statistically

Report per-query metric differences with a confidence interval (e.g. bootstrap or paired test). If the interval includes zero, the change is inconclusive — add queries or don't ship. Confirm on held-out queries, then gate CI on the metric to catch regressions from model swaps or index changes.

## Rules

- Two ground truths: labeled relevance and exact search — don't conflate them.
- Diagnose layer by layer: index → model → chunking → filters → candidate depth.
- Compare models on your labeled data, not leaderboard rank alone.
- Every fix is validated on held-out queries with uncertainty reported.
- Keep the labeled set as a regression gate.

## Examples

**"Results are random" in a German knowledge base.** ANN vs exact recall@10 was 0.98 — index fine. Exact search was also poor: the model was English-only. A multilingual model raised recall@10 on the labeled set from 0.52 to 0.81 (CI excluded zero).

**Reranker didn't help.** Adding a cross-encoder barely moved nDCG@10. Recall@50 of the first stage was only 0.6 — relevant docs never reached the reranker. Increasing first-stage depth and adding a lexical retriever fixed it.

## Common Mistakes

- **Tuning HNSW before checking exact search.**
- **Choosing a model from a leaderboard** without testing on your queries.
- **Twenty hand-picked queries** as the evaluation — too small to detect realistic gains.
- **Tuning and reporting on the same queries** — overfit.
- **Using metadata filters as if they ranked text.**

## When NOT to Use

- Latency or throughput problems with acceptable relevance — use `diagnose-slow-vector-search`.
- End-to-end RAG answer quality issues that persist with good retrieval — evaluate generation (see `write-eval-suite`).
- Pure keyword search systems — see `apply-bm25-ranking`.
