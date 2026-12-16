---
name: audit-llm-task-fit
description: Use when someone proposes using an LLM or agent for a task — a new AI feature, an automation, a batch pipeline over many documents — before building it, especially when the task involves exact computation, strict determinism, real-time latency, or zero error tolerance, or when no one has tried a single real example by hand or estimated the token cost at full scale.
source: Martin Zinkevich (Google), "Rules of Machine Learning" (2017) — Rule 1, don't be afraid to launch without ML; Anthropic, "Building effective agents" (2024); Chip Huyen, "AI Engineering" (O'Reilly, 2025); Google PAIR, "People + AI Guidebook" (2019, updated 2021) — user needs and when AI adds value; muratcankoylan/Agent-Skills-for-Context-Engineering project-development (MIT)
tags: [llm-feasibility, ai-product, task-model-fit, cost-estimation, llm-pipeline, build-vs-buy]
related: [design-multi-agent-architecture, apply-evaluation-driven-development, design-agentic-workflow, apply-llm-resource-limits, write-eval-suite]
---

# Audit LLM Task Fit

Before writing automation, check the task against LLM strengths and weaknesses, run one real example by hand, estimate cost at full volume, and design a staged pipeline that isolates the LLM call — so you don't spend weeks automating something a model can't do reliably or a rule could do for free.

## Why This Is Best Practice

**Adopted by:** Google's Rules of Machine Learning open with "don't be afraid to launch a product without machine learning"; Anthropic's agent guidance says to start with the simplest solution, often a single LLM call or none; Huyen's *AI Engineering* and Google PAIR's guidebook both start AI projects with whether the use case benefits from AI at all.
**Impact:** Mismatched tasks (exact arithmetic, deterministic output, sub-second latency, zero tolerance for error) fail in production after the build is done. A ten-minute manual test predicts most of this; a token-cost estimate catches pipelines that are uneconomic at scale before they're built.
**Why best:** The alternative — build first, evaluate later — commits engineering time before the core assumption ("a model can do this well enough") has been tested.

Sources: Zinkevich (2017); Anthropic (2024); Huyen (2025); Google PAIR (2021)

## Steps

### 1. Define input, output, and acceptable error

Write one real input and the exact output you need. State the tolerable error rate and the cost of an error (annoyance vs financial/legal/safety harm).

### 2. Score the task against fit signals

| Good fit | Poor fit |
|----------|----------|
| Synthesis across sources, summarization | Exact computation, counting, precise algorithms (use code; let the LLM call tools) |
| Judgment against a rubric, classification | Byte-identical output required for the same input |
| Natural-language output | Sub-second latency budgets |
| Individual errors tolerable or reviewable | Zero error tolerance with no human review |
| Items independent (batchable) | Long chains where each step depends on the last (errors compound) |
| Knowledge the model has or you can provide in context | Proprietary knowledge you can't supply |

Poor-fit signals don't always mean "no" — they mean move that part to code, retrieval, or human review.

### 3. Try a rule or plain code first

If a regex, lookup table, SQL, or classical model meets the bar, use it.

### 4. Run a manual prototype

Paste 3–10 representative inputs (including a hard one) into the target model. Check: does it have the knowledge, can it produce the format, what's the quality, what are the failure modes? A failed manual test predicts a failed system; a passing one gives you a baseline and a starting prompt.

### 5. Estimate cost and latency at scale

items × (input tokens + output tokens) × price, plus a buffer (20–30%) for retries; per-item latency × items / concurrency. Compare with the value per successful item.

### 6. Shape a staged pipeline

Acquire → prepare → **LLM call** → parse → render. Keep everything except the LLM call deterministic; persist intermediate outputs to disk so you can rerun one stage without re-paying for the others; make stages idempotent (skip items whose output exists).

### 7. Decide and set an eval bar

Go / no-go / go-with-human-review, plus the metric and threshold that will gate launch (`apply-evaluation-driven-development`).

## Rules

- Never automate before one real example works by hand.
- Push exact computation, lookups, and formatting checks to code.
- Estimate full-scale token cost before building.
- Isolate the non-deterministic LLM stage; cache its outputs.
- Start with a single call; add agents only on evidence.

## Examples

**Invoice extraction:** Manual test on 10 invoices: field extraction excellent; totals sometimes mis-added. Decision: LLM extracts line items; code computes and validates totals; mismatches go to a review queue.

**Real-time fraud scoring:** Required <50 ms per transaction and deterministic audit trails. Poor fit; a gradient-boosted model was kept, with an LLM used offline to summarize flagged cases for analysts.

**Batch tagging of 2M documents:** Cost estimate at the planned model exceeded the budget by an order of magnitude; a smaller model hit the quality bar on a 200-item sample and made the project viable.

## Common Mistakes

- **Building the pipeline before a manual test.**
- **Asking the model to do arithmetic or exact matching** instead of calling code.
- **Monolithic scripts** that re-run every LLM call to fix a parsing bug.
- **Ignoring cost until the first invoice.**
- **Expecting perfect format compliance** instead of tolerant parsing plus validation.

## When NOT to Use

- The LLM feature is already validated and you are improving quality — use `apply-evaluation-driven-development`.
- Choosing agent architecture for a validated task — use `design-multi-agent-architecture` or `design-agentic-workflow`.
