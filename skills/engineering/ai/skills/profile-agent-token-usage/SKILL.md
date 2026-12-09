---
name: profile-agent-token-usage
description: Use when AI agent or LLM costs are rising, sessions hit context limits, or responses slow down — and nobody knows which part of the workload (instructions, tool outputs, conversation history, model choice, output verbosity) consumes the tokens, so optimizations are guesses.
source: OpenTelemetry Semantic Conventions for Generative AI (gen_ai.usage.* attributes); Anthropic and OpenAI API documentation — usage fields, pricing, prompt caching; FinOps Foundation, FinOps Framework; caveman agent skills (caveman-stats, JuliusBrussee/caveman), MIT
tags: [token-usage, llm-cost, observability, finops, ai-agents, prompt-caching]
related: [optimize-agent-instruction-tokens, apply-concise-agent-output, design-agent-context, design-subagent-output-contracts, apply-llm-resource-limits]
---

# Profile Agent Token Usage

Measure token usage from real logs — by input vs output, cached vs uncached, component, tool and model — find the biggest consumers, optimize those first, and track the effect.

## Why This Is Best Practice

**Adopted by:** OpenTelemetry's semantic conventions for generative AI define standard token-usage attributes, and LLM observability tools (Langfuse, Helicone, Datadog LLM Observability, LangSmith) report usage per call; model APIs return exact token counts in every response. FinOps practice applies the same "measure, allocate, optimize" loop to cloud and AI spend. The caveman collection includes session token statistics read directly from logs rather than estimated by the model.
**Impact:** API usage fields give exact input, output and cached-token counts, so profiling replaces guesswork with data; providers price output tokens higher than input tokens and discount cached input heavily, so knowing the mix shows where savings are largest. FinOps practice consistently finds that visibility into spend by component is the precondition for sustained cost reduction.
**Why best:** The alternatives — optimizing by intuition, or watching only the monthly bill — target the wrong components and can't show whether changes helped. Measured breakdowns point to the few largest consumers, such as bloated instructions or verbose tool outputs.

Sources: OpenTelemetry, "Semantic conventions for generative AI systems"; Anthropic API documentation (usage, prompt caching, pricing); OpenAI API documentation (usage, prompt caching); FinOps Foundation, FinOps Framework; JuliusBrussee/caveman `caveman-stats`

## Steps

### 1. Collect exact usage data

Record the usage fields returned by the API (input, output, cache read/write tokens) per call, with model, session, task, and which agent or tool made the call. Use OpenTelemetry GenAI attributes or an LLM observability tool. Don't rely on model self-estimates.

### 2. Break down by component

| Component | Typical waste |
|-----------|---------------|
| System prompt / always-on instructions | Long rules files loaded every turn |
| Conversation history | Never-reset sessions |
| Tool outputs | Raw logs, whole files, large search results |
| Subagent results | Verbose free-form reports |
| Model output | Filler and recaps |
| Model choice | Top-tier model on mechanical tasks |

### 3. Find the top consumers

Rank components by total tokens and cost; focus on the top two or three.

### 4. Apply targeted optimizations

- Instructions: prune and compress (`optimize-agent-instruction-tokens`).
- History: reset at task boundaries; hand off concisely (`design-agent-context`).
- Tool and subagent output: summaries and output contracts (`design-subagent-output-contracts`).
- Output: concise-output rules (`apply-concise-agent-output`).
- Caching: structure prompts so stable prefixes are cacheable.
- Model: use cheaper models for mechanical tasks.

### 5. Measure the effect

Compare tokens, cost, latency and task success before and after on comparable workloads. Keep changes that reduce cost without hurting quality.

### 6. Set budgets and alerts

Set per-session or per-task token budgets and alerts for anomalies (`apply-llm-resource-limits`); review usage regularly.

## Rules

- Use API-reported usage, not estimates.
- Separate input, output and cached tokens.
- Attribute usage to components, tools and models.
- Optimize the largest consumers first.
- Verify quality is maintained after each optimization.
- Set budgets and alerts.

## Examples

**Coding-agent team with doubled monthly spend:** Logging usage per call shows 38% of input tokens are a 4,000-token rules file loaded on every turn, 27% are raw test logs returned by a tool, and output is 12% of tokens but 35% of cost. Actions: compress the rules file to 1,500 tokens, make the test tool return only failures, add concise-output rules, and enable prompt caching for the stable system prompt. Spend falls 45% with unchanged task success rates.

## Common Mistakes

- **Guessing:** optimizing prompts that weren't the problem.
- **Total-only tracking:** no idea which component grew.
- **Ignoring output pricing:** output tokens cost more.
- **No quality check:** savings that break tasks.
- **Uncacheable prompts:** dynamic content placed before stable instructions.

## When NOT to Use

- Prototypes with negligible spend.
- Choosing models on capability alone — use evaluations first.
- Enforcing hard per-user limits in a product — use `apply-llm-resource-limits`.
