---
name: design-semantic-llm-cache
description: Use when LLM API cost or latency is high because users ask the same questions in different words, when adding a cache in front of an LLM or RAG endpoint, or when an existing semantic cache returns wrong or stale answers and its similarity threshold, scoping, or invalidation need tuning.
source: Redis documentation — LangCache and "Semantic caching" with vector search; zilliztech/GPTCache project documentation; Anthropic and OpenAI prompt-caching documentation (exact-prefix caching, for contrast); redis/agent-skills redis-semantic-cache (MIT)
tags: [semantic-cache, llm-cost, caching, embeddings, vector-search, latency]
related: [design-caching-strategy, design-rag-pipeline, design-redis-key-schema, write-eval-suite, design-semantic-intent-router]
---

# Design Semantic LLM Cache

Put a cache-aside layer in front of LLM calls that matches new prompts to previously answered ones by embedding similarity, scoped per task and context, with a threshold tuned on labeled pairs and an invalidation story — so repeated intents are served instantly without returning wrong answers.

## Why This Is Best Practice

**Adopted by:** Semantic caching is offered as a managed feature or library by Redis (LangCache, RedisVL `SemanticCache`), Zilliz (GPTCache), and API gateways; it complements, not replaces, providers' exact-prefix prompt caching.
**Impact:** Support, FAQ, and internal-assistant traffic contains many paraphrases of the same question; serving them from cache removes an LLM call (cost) and returns in milliseconds (latency). The risk is a false hit — a confidently wrong answer for a semantically close but different question.
**Why best:** Exact-match caching misses paraphrases; caching without scoping or threshold tuning leaks answers across tasks, users, or document versions. A scoped, evaluated semantic cache captures the savings while bounding the error rate.

Sources: redis.io/docs — LangCache, RedisVL semantic cache; zilliztech/GPTCache docs; Anthropic and OpenAI prompt caching docs; redis/agent-skills

## Steps

### 1. Confirm the workload is cacheable

Good fits: FAQ/support answers, classification, extraction over stable inputs, RAG answers over slowly changing corpora. Poor fits: personalized answers, answers depending on live data, creative generation where variety is desired, and multi-turn turns whose meaning depends on history.

### 2. Define the cache key scope

The embedding of the prompt is only part of the key. Partition (separate caches or filter attributes) by everything that changes the correct answer: task type, model and system-prompt version, tenant or permission scope, locale, and corpus/document version for RAG. Never let one user's cached answer containing private data serve another user.

### 3. Normalize what you embed

Embed the user's question (after removing boilerplate and volatile parts like timestamps), not the full prompt with retrieved context. Use one embedding model for writes and lookups; changing models invalidates the cache.

### 4. Implement cache-aside

1. Embed query → nearest-neighbor search within the scope.
2. If best similarity ≥ threshold → return cached answer (log the hit with score).
3. Else call the LLM, validate the response (not an error, refusal, or low-confidence answer), then store prompt, embedding, response, and scope attributes with a TTL.

### 5. Tune the threshold on labeled pairs

Build a set of query pairs labeled "same answer" / "different answer" from real traffic, including near-misses (same words, different meaning: "cancel my order" vs "cancel my subscription"). Sweep the threshold and pick the point meeting your false-hit tolerance; stricter for customer-facing or regulated answers, looser for internal tools. Re-tune when the embedding model changes.

### 6. Plan invalidation and freshness

TTL every entry; purge by scope when the underlying documents, prompts, or model version change; allow manual eviction of a reported bad answer.

### 7. Monitor quality, not just hit rate

Track hit rate, similarity-score distribution of hits, cost saved, and sampled human or LLM-judge review of hits. Rising hit rate with falling answer quality means the threshold is too loose.

## Rules

- Scope by task, prompt/model version, permission boundary, and corpus version.
- Same embedding model for reads and writes.
- Threshold chosen from labeled pairs, not a default.
- Cache only validated, successful responses.
- Every entry has a TTL and a purge path.
- Never share cached answers across users when answers can contain private data.

## Examples

**Support assistant.** Separate scopes for `billing` and `technical` intents, keyed also by `kb_version`. Threshold set from 600 labeled pairs where false hits were judged costly; hits are served with the cached answer plus source links. Knowledge-base republish bumps `kb_version`, implicitly invalidating old entries.

**False-hit bug.** "How do I delete my account?" was served the cached answer to "How do I delete my repository?" Root cause: a loose threshold and a single shared cache. Fix: intent-scoped caches and a stricter threshold validated on near-miss pairs.

## Common Mistakes

- **Embedding the whole prompt including retrieved context** — matches on boilerplate, not the question.
- **One global cache for all tasks** — cross-task false hits.
- **Caching error or refusal responses.**
- **No invalidation on document updates** — stale answers persist.
- **Measuring success by hit rate alone.**

## When NOT to Use

- Identical long prompt prefixes (system prompts, documents) — use the provider's prompt caching instead or in addition.
- Highly personalized or real-time-data answers.
- Low-traffic endpoints where cache infrastructure costs more than the LLM calls saved.
- Routing a message to a handler rather than reusing an answer — use `design-semantic-intent-router`.
