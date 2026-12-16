---
name: run-idea-refinement
description: Use when an idea is still vague — a feature, product, or project concept — and you need to expand options before committing, stress-test the assumptions behind it, and converge on one direction with a scoped MVP and an explicit list of what you won't do.
source: addyosmani/agent-skills idea-refine (MIT); UK Design Council, Double Diamond (2005) — diverge then converge; Marty Cagan, "Inspired" (2nd ed., 2017) — risk assumptions; Eric Ries, "The Lean Startup" (2011) — MVP and leap-of-faith assumptions
tags: [ideation, divergent-thinking, convergent-thinking, mvp-scoping, assumption-testing, product-discovery]
related: [run-intent-discovery-interview, apply-design-thinking, run-design-brainstorm, apply-spec-driven-development, apply-yagni-principle]
---

# Run Idea Refinement

Frame the idea as a person and a problem, generate a handful of genuinely different variations, evaluate them against value, feasibility, and fit, then converge on one direction written up as problem statement, recommended direction, key assumptions to validate, MVP scope, and a "not doing" list.

## Why This Is Best Practice

**Adopted by:** The Design Council's Double Diamond (diverge, then converge) is the standard design-process model; Cagan's product discovery tests value, usability, feasibility, and viability risks before building; Lean Startup frames ideas as assumptions to validate with an MVP.
**Impact:** Exploring several options before choosing avoids anchoring on the first idea; listing assumptions exposes the ones that would kill the idea; an explicit "not doing" list prevents scope creep.
**Why best:** The alternatives — building the first idea, or brainstorming dozens of shallow options without converging — either miss better directions or never decide. A small, reasoned set of variations plus a written convergence produces a buildable plan.

Sources: addyosmani/agent-skills idea-refine; Design Council, Double Diamond (2005); Cagan, *Inspired* (2017); Ries, *The Lean Startup* (2011)

## Steps

### 1. Frame: who and what problem

One sentence: "[person] struggles with [problem] when [situation]." If you can't write it, interview first (`run-intent-discovery-interview`).

### 2. Diverge: 5–8 variations

Make them differ in kind — different user, mechanism, scope, or business model — each with a one-line reason it exists. Use the existing codebase or assets as constraints and opportunities.

### 3. Evaluate

For each: value to the person, feasibility, effort, fit with strategy, riskiest assumption. Push back on weak options specifically.

### 4. Converge: pick one direction

Explain why it beats the runners-up.

### 5. Write the brief

- Problem statement
- Recommended direction
- Key assumptions to validate (and how)
- MVP scope
- Not doing (and why)
- Open questions

### 6. Hand off

To a spec (`apply-spec-driven-development`) or a cheap assumption test.

## Rules

- Start from a person and a problem.
- Variations must differ in kind, not wording.
- Name the riskiest assumption of each option.
- Always converge to one recommendation.
- Write the "not doing" list.

## Examples

**"An AI feature for our note app."** Variations: auto-tagging, meeting-note summaries, semantic search, writing assistant, weekly digest, Q&A over notes. Evaluation favors semantic search (frequent pain, existing embeddings infra). Brief: MVP search over the last 1,000 notes; riskiest assumption "users search enough to notice"; not doing chat UI or writing assistant this quarter.

## Common Mistakes

- **20+ shallow ideas.**
- **Yes-machine** — no critique.
- **Skipping "who is this for."**
- **Plans without assumptions.**
- **Never converging.**

## When NOT to Use

- The intent itself is unclear — use `run-intent-discovery-interview`.
- Full human-centered design projects — use `apply-design-thinking`.
- Idea is decided and needs a spec — use `apply-spec-driven-development`.
