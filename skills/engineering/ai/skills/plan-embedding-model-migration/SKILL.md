---
name: plan-embedding-model-migration
description: Use when switching a production search or RAG system to a different embedding model, provider, or vector dimension, re-embedding a corpus, or adding a new vector type (such as sparse or lexical vectors) alongside existing ones — and the system must stay available and roll back safely if the new model is worse.
source: Qdrant documentation (Embedding model migration tutorial — blue-green and named-vector migration; Collection aliases; Update vectors); Milvus and Pinecone documentation on collection aliases / namespaces for reindexing; Martin Fowler, "BlueGreenDeployment" (2010) and "ParallelChange" (Danilo Sato, 2014); Kleppmann, "Designing Data-Intensive Applications" (2017) ch. 11 (dual writes and change capture); qdrant/skills qdrant-model-migration (Apache-2.0)
tags: [embeddings, model-migration, vector-database, zero-downtime, reindexing, rag]
related: [diagnose-vector-search-quality, plan-zero-downtime-postgres-migration, calculate-vector-database-capacity, design-rag-pipeline, write-eval-suite]
---

# Plan Embedding Model Migration

Treat an embedding model change as a data migration: vectors from different models are incompatible, so build the new vector space alongside the old one, dual-write and backfill without letting stale backfills overwrite newer data, compare quality on labeled queries, switch the query model and index together, and retire the old space only after a rollback window.

## Why This Is Best Practice

**Adopted by:** Vector databases document alias-based blue-green collection swaps (Qdrant, Milvus, Elasticsearch/OpenSearch index aliases) and side-by-side named vectors for model migrations; blue-green deployment and parallel change (expand-contract) are long-established release patterns.
**Impact:** Mixing embeddings from two models in one vector space produces meaningless similarities; switching the query model before the corpus is fully re-embedded silently breaks search for un-migrated documents. Re-embedding large corpora takes hours to days, during which writes keep arriving.
**Why best:** Big-bang re-index-and-swap risks downtime and offers no rollback; in-place overwrite destroys the fallback. Parallel spaces with dual writes keep the old system serving until the new one is proven.

Sources: Qdrant docs — Embedding model migration, Collection aliases; Fowler, "BlueGreenDeployment" (2010); Sato, "ParallelChange" (2014); Kleppmann (2017); qdrant/skills

## Steps

### 1. Decide whether you must re-embed

Must re-embed: different provider, architecture, or dimension count. Often avoidable: adding a lexical/sparse leg (generate only the new vectors, or build a full-text index from stored text), reducing dimensions of a Matryoshka model, or changing quantization (the engine re-quantizes).

### 2. Validate the new model before migrating

Score old and new models on the labeled query set (see `diagnose-vector-search-quality`) on a sample of the corpus. Don't migrate on leaderboard claims alone.

### 3. Create the parallel vector space

Either a new named vector/field in the existing collection (if the engine supports adding one) or a new collection with the new dimensions and metric. Applications address collections through an alias so cutover is a pointer change. Size it — both spaces coexist for a while (see `calculate-vector-database-capacity`).

### 4. Dual-write, then backfill

Turn on dual writes for new and updated documents first, preserving IDs. Then backfill existing documents in batches with parallel streams. Prevent a stale backfill from overwriting newer writes or resurrecting deleted documents: pause updates/deletes during backfill, use insert-only/skip-existing modes for new collections, or reconcile with version numbers and tombstones. Retry and reconcile failed writes to either side.

### 5. Verify completeness and quality

Counts match (per tenant if multi-tenant); spot-check payloads copied; run the labeled evaluation and shadow queries comparing old and new results on live traffic samples.

### 6. Cut over atomically

Switch the query embedding model and the target (alias or vector field name) in the same release; a query embedded with the new model must never hit old vectors.

### 7. Keep a rollback window, then retire

Keep dual writes and the old space during an observation period with quality and latency monitoring. Retire old vectors/collections only after all readers have switched and rollback is no longer needed.

## Rules

- Never mix vectors from different models in one vector space.
- Evaluate the new model on labeled data before migrating.
- Alias or field indirection so cutover is one change.
- Dual writes start before backfill; backfill can't overwrite newer data.
- Query model and index switch together.
- Old space is deleted last, after a rollback window.

## Examples

**Provider switch on 30M chunks.** New collection behind alias `docs`; dual writes enabled; backfill with insert-only mode over 3 days while deletes were journaled and replayed after; labeled recall@10 improved and shadow traffic matched expectations; alias swapped together with the query-embedding config; old collection kept two weeks, then dropped.

**Avoided re-embedding.** Team wanted hybrid search; instead of re-embedding, they generated only sparse vectors into a new field and backfilled them, leaving dense vectors untouched.

## Common Mistakes

- **Switching query model before backfill completes.**
- **Backfill overwriting documents updated after the scan began.**
- **Alias swap without copying payloads** — aliases redirect, they don't copy data.
- **Deleting old vectors immediately after cutover** — no rollback.
- **Co-locating very large multivectors during a long migration** — keep them on disk; they slow all queries.

## When NOT to Use

- Prototype indexes that can be dropped and rebuilt offline.
- Tuning index parameters or quantization only — no re-embedding needed; see `configure-hnsw-vector-index`.
- Relational schema migrations — see `plan-zero-downtime-postgres-migration`.
