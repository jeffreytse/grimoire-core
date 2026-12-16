---
name: design-llm-model-routing
description: Use when an LLM application or agent sends every request — file reads, formatting, classification, hard reasoning — to the same premium model and costs or latency are too high, or when deciding which model tier a sub-agent or pipeline step should use.
source: Chen, Zaharia, Zou, "FrugalGPT — How to Use Large Language Models While Reducing Cost and Improving Performance" (arXiv 2305.05176, 2023); Ong et al., "RouteLLM — Learning to Route LLMs with Preference Data" (arXiv 2406.18665, 2024); Anthropic, "Building Effective Agents" (2024) — routing workflow; OpenAI and Anthropic model-selection guides; zscole/model-hierarchy-skill model-hierarchy (MIT)
tags: [llm-routing, model-selection, llm-cost-optimization, model-cascade, agent-cost, latency]
related: [design-semantic-intent-router, apply-subagent-driven-development, profile-agent-token-usage, write-eval-suite, apply-evaluation-driven-development]
---

# Design LLM Model Routing

Classify each task by the capability it needs and send it to the cheapest model tier that passes your evals for that task class, escalating to a stronger model on measured failure rather than by default.

## Why This Is Best Practice

**Adopted by:** Anthropic describes routing as a core agent workflow pattern (send easy questions to smaller models, hard ones to more capable ones); FrugalGPT and RouteLLM showed in research settings that cascades and learned routers can match a strong model's quality on benchmarks at a fraction of the cost; providers ship small/fast model tiers specifically for high-volume, low-difficulty work.
**Impact:** Price per token between small and frontier tiers typically differs by more than an order of magnitude, and much agent traffic is routine (lookups, formatting, extraction, tool calls with known arguments). Sending all of it to the top tier wastes money and adds latency.
**Why best:** Routing on evidence (per-class evals) instead of intuition avoids both failure modes — overpaying for trivial work and silently degrading quality by downgrading tasks a small model can't do.

Sources: FrugalGPT (2023); RouteLLM (2024); Anthropic, "Building Effective Agents" (2024)

## Steps

### 1. Inventory the task classes

Log a representative sample of real requests and group them: routine (single-step, deterministic, well-specified), moderate (multi-step, some judgment, code edits in a known pattern), complex (ambiguous, novel design, multi-hop reasoning, high stakes).

### 2. Note hard capability constraints

Vision/audio input, context length, tool-use support, structured-output support, data-residency limits. A model lacking a required capability is excluded regardless of price.

### 3. Build a small eval set per class

20–100 examples with pass criteria per class. Without this you are guessing.

### 4. Score each tier per class

Run candidate models; record pass rate, cost per *successful* task (including retries), and p95 latency. Choose the cheapest tier whose pass rate meets the class's bar.

### 5. Pick a routing mechanism

- **Static by call site** — each pipeline step or sub-agent has a fixed tier (simplest; start here).
- **Classifier router** — a cheap model or rules classify the request first.
- **Cascade** — try the cheap model; escalate when a verifier, schema check, test, or confidence signal fails.

### 6. Define escalation triggers

Failed validation, failed tests, tool-call errors, repeated loops, user-flagged dissatisfaction, or explicit high-stakes markers (security, money, irreversible actions) escalate to the next tier. Never let a cheap model's failure become the final answer silently.

### 7. Monitor and re-tune

Track per-class quality, escalation rate, and spend. Re-run the evals when models or prices change; a router tuned last quarter may be wrong now.

## Rules

- Capability constraints first, price second.
- Route on measured pass rate per task class, not on vibes.
- Compare cost per successful task, not per token.
- Escalate on failure signals; never downgrade high-stakes or irreversible actions.
- Keep the routing decision observable (log tier and reason per call).
- Re-evaluate when models or prices change.

## Examples

**Coding agent:** File reads, grep summaries, and commit messages go to a small model; multi-file refactors go to the mid tier; architecture decisions and security reviews go to the top tier. Spend drops while review findings stay unchanged on the eval set.

**Support classifier cascade:** A small model labels tickets with a confidence score; anything below threshold or labeled "billing dispute" escalates. Escalation runs at about 15% of traffic in this hypothetical, so the premium model sees a small slice.

**Vision constraint:** Screenshot triage cannot use a text-only model, so the cheapest vision-capable model is the floor for that class.

## Common Mistakes

- Picking tiers from a pricing table without any evals.
- Measuring per-token cost and ignoring retries and escalations.
- A cascade with no verifier, so cheap-model errors pass through.
- Routing by request length as a proxy for difficulty.
- Hard-coding model names and prices in prompts or docs that go stale.

## When NOT to Use

- Low-volume apps where the total model bill is negligible — use the best model and move on.
- Single-step tasks where every request is already the same class.
- Before you have any quality evals — build those first.
