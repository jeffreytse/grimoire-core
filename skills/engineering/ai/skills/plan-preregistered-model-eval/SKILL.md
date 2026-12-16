---
name: plan-preregistered-model-eval
description: Use when about to run a paid or large-scale evaluation of AI models, prompts, agents, or skills — comparing arms, choosing a model, or proving a change helps — and you need to fix the decision, metrics, judge, and stop rules in advance, dry-run it for free, and pilot it cheaply before spending the full budget.
source: Center for Open Science, preregistration guidance; Brian Nosek et al., "The preregistration revolution" (PNAS, 2018); Anthropic, "Demystifying evals for AI agents" (2025) and OpenAI evals guidance; Lianmin Zheng et al., "Judging LLM-as-a-Judge" (NeurIPS 2023) — judge biases; garrytan/gstack eval-plan (MIT)
tags: [llm-evaluation, preregistration, experiment-design, ai-agents, llm-as-judge, cost-control]
related: [write-eval-suite, apply-evaluation-driven-development, design-agentic-workflow, apply-goal-driven-execution, profile-agent-token-usage]
---

# Plan Preregistered Model Eval

Before spending on an eval, write down the decision it informs, the arms, metrics, pass bars, judge, sample size, and stop rules; freeze that plan; dry-run the whole pipeline with stub models at zero cost; run a tiny priced pilot; and ask for budget approval with the measured cost table.

## Why This Is Best Practice

**Adopted by:** Preregistration is standard in clinical trials and increasingly in psychology and economics to prevent outcome-driven analysis (Nosek et al.). AI labs' eval guidance stresses clear success criteria, calibrated graders, and reading transcripts. gstack's `/eval-plan` applies these to paid agent evals.
**Impact:** Without preregistration, teams change metrics or slices after seeing results and "find" improvements that are noise. LLM judges show position, verbosity, and self-preference biases (Zheng et al.), so blinding and checking the judge matter. Dry runs and pilots catch broken harnesses before the budget is spent.
**Why best:** The alternatives — launching the full run and deciding what it means afterward — waste money on broken pipelines and invite p-hacking. A frozen plan plus staged spend yields trustworthy, affordable decisions.

Sources: COS preregistration; Nosek et al. (2018); Anthropic and OpenAI eval guidance; Zheng et al. (2023); garrytan/gstack

## Steps

### 1. Size the question

What decision changes with the result? At least two outcomes with different actions. If no action changes, don't run it.

### 2. Preregister

Arms (models/prompts/configs) and price per item; primary metric and pass bar; secondary diagnostics declared up front; sample size; stop rules (futility, cost cap, interim look).

### 3. Choose and check the judge

Prefer programmatic checks. If using an LLM judge, use a different model family from the arms, blind it (labels A/B only, no model names), randomize order, and validate it against a hand-labelled set.

### 4. Blind the candidates

Tasks should look like real work — no "eval" or "test" wording that changes behavior; realistic project layouts.

### 5. Dry-run at zero cost

Stub models through the full harness: tasks load, graders run, results table fills, costs compute.

### 6. Priced pilot

Run ~3 items per arm; read every transcript; measure real cost and noise; fix problems.

### 7. Ask for approval

Present the frozen plan, pilot findings, and a spend table; run the full eval only after approval; report against the preregistered metric even if disappointing.

## Rules

- No full run without a frozen plan.
- Metrics and slices fixed before results.
- Judge validated, blinded, different family.
- Dry run, then pilot, then budget.
- Report the preregistered result first.

## Examples

**Choosing a coding-agent model:** Decision: switch default model if pass rate improves ≥5 points at ≤1.3× cost. 120 tasks, unit-test grading, cost cap $800, futility stop at 40 tasks. Dry run found a grader path bug; pilot showed one arm timing out from a config error. The full run then answered the question within budget.

## Common Mistakes

- **Choosing metrics after seeing results.**
- **Same-family LLM judge** grading its own outputs.
- **Eval-flavored prompts** that change behavior.
- **Skipping transcript review.**
- **No cost cap.**

## When NOT to Use

- Small, free, local evals for quick iteration — use `apply-evaluation-driven-development`.
- Building a standing regression eval suite — use `write-eval-suite`.
- Production A/B tests with users.
