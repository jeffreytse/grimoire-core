---
name: apply-verbalized-sampling
description: Use when an LLM keeps giving the same few predictable answers — brainstorming returns near-identical ideas, "write 10 jokes/names/taglines" yields variations on one theme, synthetic data or test personas lack variety, or raising temperature only adds noise — and you need genuinely diverse candidates from an aligned chat model.
source: Jiayi Zhang et al., "Verbalized Sampling — How to Mitigate Mode Collapse and Unlock LLM Diversity" (arXiv 2510.01171, 2025); Robert Kirk et al., "Understanding the Effects of RLHF on LLM Generalisation and Diversity" (ICLR 2024); Alex Osborn, "Applied Imagination" (1953) — quantity and deferred judgment in ideation; NeoLabHQ/context-engineering-kit create-ideas (GPL-3.0)
tags: [verbalized-sampling, mode-collapse, output-diversity, brainstorming, synthetic-data, prompt-engineering]
related: [design-prompt, run-design-brainstorm, run-idea-refinement, apply-llm-reasoning-technique]
---

# Apply Verbalized Sampling

Ask the model for several responses together with the probability it assigns each, and explicitly request some from the low-probability tails of its distribution, so an alignment-tuned model surfaces the range of answers it knows instead of collapsing onto the single most typical one.

## Why This Is Best Practice

**Adopted by:** Verbalized sampling was introduced by Zhang et al. (2025) as a training-free, model-agnostic prompt that works through any chat API; it addresses mode collapse, which Kirk et al. documented as a side effect of RLHF (lower output diversity than the base model). It extends the long-standing ideation principle of generating many options before judging them.
**Impact:** Zhang et al. report substantially higher diversity on creative writing, dialogue simulation, and synthetic data generation without loss of quality or safety, with larger gains for more capable models. Plain "give me 10 ideas" often returns paraphrases of one idea because each item is still drawn from the collapsed mode.
**Why best:** Temperature adds token-level randomness, not conceptual variety; repeated sampling returns the same mode. Asking for a distribution — with explicit probabilities and tail sampling — changes what the model is asked to produce, recovering diversity cheaply in a single call.

Sources: Zhang et al. (2025); Kirk et al. (2024); Osborn (1953)

## Steps

### 1. Confirm mode collapse

Generate the list the usual way 2–3 times. If items cluster around one theme or repeat across runs, verbalized sampling applies.

### 2. Ask for a distribution, not a list

Template:

> Generate {k} responses to the request below. For each, give the text and the probability you'd assign to it as a response. Sample from the full distribution: make the first {m} typical responses (probability above 0.8) and the remaining responses from the tails (probability below 0.1), each exploring a genuinely different region. No two responses may share the same core idea.

Typical k is 5–10. Adjust the split: more tail items for ideation, more typical items for safe defaults.

### 3. Parse into structured output

Request JSON (`[{"text":..., "probability":...}]`) so items can be filtered, deduplicated, and sorted.

### 4. Repeat to build a larger pool

For large sets (synthetic data, many names), run several calls, optionally telling each call which ideas already exist to avoid, then deduplicate semantically.

### 5. Then converge

Diversity is the divergent phase. Score or shortlist with explicit criteria (or a judge) afterwards; don't ask the generator to judge while generating.

## Rules

- Ask for multiple responses with verbalized probabilities in one call.
- Explicitly request tail (low-probability) responses for diversity.
- Require each response to differ in core idea, not wording.
- Separate generation from selection.
- Treat the stated probabilities as a diversity lever, not as calibrated likelihoods.

## Examples

**Product naming:** "Give 10 names for a budgeting app" returned ten variants of "Budget/Penny/Coin + suffix" across three runs. A verbalized-sampling prompt (3 typical, 7 tail) returned names drawn from metaphors, verbs, invented words, and foreign roots; the team shortlisted two tail candidates.

**Synthetic personas:** Test-user personas for a support bot were all polite, tech-literate, and similar in age. Sampling personas with probabilities and a tail requirement produced varied ages, expertise levels, moods, and phrasing, which surfaced bot failures the uniform set had missed.

## Common Mistakes

- **Raising temperature** and getting incoherent rather than diverse output.
- **Asking for "creative" or "unique" ideas** without changing the sampling request.
- **Treating the verbalized probabilities as true likelihoods.**
- **Judging during generation,** which pulls the model back to the safe mode.
- **Using it where one correct answer is wanted.**

## When NOT to Use

- Tasks with a single correct answer (math, extraction, classification).
- Safety-sensitive outputs where tail responses are unacceptable without review.
- Facilitating a human brainstorming session — use `run-design-brainstorm`.
