---
name: optimize-llm-prompt-caching
description: Use when an LLM application or agent resends a large, mostly repeated prompt on every call — long system prompt, tool definitions, few-shot examples, growing conversation history — and input-token cost or time-to-first-token is high, or the provider dashboard shows few cached tokens despite the repetition.
source: Anthropic, "Prompt caching" documentation (docs.anthropic.com); OpenAI, "Prompt caching" guide (platform.openai.com); Google, Gemini API "Context caching" documentation; vLLM, "Automatic Prefix Caching" documentation; Lianmin Zheng et al., "SGLang — Efficient Execution of Structured Language Model Programs" (RadixAttention, 2024); Yichao Ji (Manus), "Context Engineering for AI Agents — Lessons from Building Manus" (2025); muratcankoylan/Agent-Skills-for-Context-Engineering context-optimization (MIT)
tags: [prompt-caching, kv-cache, llm-cost, latency, ai-agents, token-efficiency, cost-reduction]
related: [profile-agent-token-usage, optimize-agent-instruction-tokens, design-agent-context-compaction, apply-llm-resource-limits, design-caching-strategy]
---

# Optimize LLM Prompt Caching

Order every prompt from most stable to least stable, keep the stable prefix byte-identical across calls, append rather than edit history, and measure cache-hit rate — so the provider or inference server reuses computed prefixes instead of reprocessing them.

## Why This Is Best Practice

**Adopted by:** Anthropic, OpenAI, and Google all offer prefix caching with discounted cached input; open-source servers (vLLM, SGLang) implement automatic prefix caching. Manus describes KV-cache hit rate as the single most important metric for a production agent, because agent loops resend long, mostly identical prefixes on every step.
**Impact:** Providers bill cached input tokens at a fraction of normal input price and serve them with lower latency (see each provider's pricing page for current rates). Agents, whose input-to-output token ratio is very high, benefit most. A one-character change early in the prompt silently forfeits all of it.
**Why best:** Caching is the cheapest optimization available — it changes no model behavior and no output — but only works if the prompt is structured for it. Teams often pay full price because a timestamp or reordered tool list sits at the top of the prompt.

Sources: Anthropic, OpenAI, Google caching docs; vLLM docs; Zheng et al. (2024); Ji/Manus (2025)

## Steps

### 1. Measure the baseline

Log cached vs uncached input tokens per call from the API usage fields (`cache_read_input_tokens`, `cached_tokens`, or equivalent). Compute hit rate per endpoint or agent.

### 2. Order the prompt by stability

1. System prompt (fixed per deployment)
2. Tool definitions (fixed order)
3. Few-shot examples and reference documents reused across calls
4. Conversation history (append-only)
5. Current user input and dynamic data — last

### 3. Remove prefix breakers

- Timestamps, request IDs, user names, or counters in the system prompt → move to the latest user message.
- Non-deterministic serialization (unsorted JSON keys, set ordering) → serialize deterministically.
- Tools added, removed, or reordered mid-session → keep the tool list fixed; restrict tool use by other means (e.g., masking or instructions) instead of editing definitions.
- Whitespace or template changes between calls → pin the prefix as a constant.

### 4. Keep history append-only

Don't rewrite or reorder earlier turns. If you must compact, do it rarely and accept one cache miss, rather than editing early messages every turn.

### 5. Configure the provider's mechanism

Where caching is explicit (e.g., cache breakpoints, cached-content objects), mark the end of the stable prefix and choose a TTL matching call frequency. Where it is automatic, ensure the prefix exceeds the provider's minimum cacheable length. For self-hosted inference, enable prefix caching and route requests sharing a prefix to the same replica.

### 6. Re-measure and guard

Compare hit rate, input cost, and time-to-first-token before and after. Add a regression check (alert when hit rate drops) — deploys that reword the system prompt or reorder tools invalidate caches globally.

## Rules

- Stable content first, dynamic content last.
- The cached prefix is byte-identical across calls.
- No timestamps or per-request IDs in the system prompt.
- Tool definitions keep a fixed order for the whole session.
- History is append-only between compactions.
- Track cache-hit rate as a first-class metric.

## Examples

**Agent with date in system prompt:** `Current time: 2026-03-04T10:15:22Z` at the top of the system prompt caused a miss on every step. Moving the time into the latest user message raised cache hits on the 12k-token prefix to nearly every call after the first.

**Dynamic tool loading:** An agent added MCP tools to the definitions list as they became relevant, invalidating the cache each time. Loading all tools up front in a fixed order and limiting which may be called by instruction restored caching.

## Common Mistakes

- **Putting user-specific or time-specific text at the top** of the prompt.
- **Re-serializing JSON** in a different key order each call.
- **Editing earlier turns** (trimming, re-summarizing) every step.
- **Prefixes below the provider's minimum** cacheable size.
- **Assuming caching is on** without reading the usage fields.

## When NOT to Use

- One-off calls with no shared prefix — there is nothing to reuse.
- Prompts that are mostly unique per call (e.g., distinct large documents) — reduce tokens instead (`profile-agent-token-usage`).
- Caching application-level responses (same question → stored answer) — use `design-caching-strategy`.
