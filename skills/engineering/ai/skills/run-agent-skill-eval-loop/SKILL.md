---
name: run-agent-skill-eval-loop
description: Use when creating or revising an agent skill, system prompt module, or reusable agent instruction and you can't tell whether it actually improves the agent's output — edits are judged by reading the skill rather than its results, there's no comparison against running without it, and fixes keep overfitting to the last example someone complained about.
source: Anthropic, Agent Skills documentation and best practices (docs.claude.com) — build evaluations first; Anthropic, "Define success criteria and build evaluations" (Claude docs); Hamel Husain, "Your AI Product Needs Evals" (2024); anthropics/skills skill-creator (Apache-2.0)
tags: [agent-skills, llm-evals, baseline-comparison, prompt-iteration, ai-agents, human-review, skill-authoring]
related: [optimize-skill-trigger-description, write-agent-instructions, apply-evaluation-driven-development, write-eval-suite, write-best-practice-skill, apply-subagent-driven-development]
---

# Run Agent Skill Eval Loop

Iterate on a skill by running realistic prompts with and without it side by side, grading results with assertions plus human review, reading the transcripts, and making general (not example-specific) revisions until the skill reliably beats the baseline.

## Why This Is Best Practice

**Adopted by:** Anthropic's skill-authoring guidance tells authors to build evaluations before writing extensive documentation and to compare against a no-skill baseline; its skill-creator automates parallel with/without runs, assertion grading, a review viewer, and blind A/B comparison. Practitioner guidance on LLM products (Husain) makes the same point: look at outputs and traces systematically rather than vibes.
**Impact:** Many skill edits make no difference or make things worse, and without a baseline you can't tell. Transcripts reveal waste — the agent spending turns on steps that don't help — and repeated work that should be bundled as a script.
**Why best:** Reviewing the skill text instead of its effects measures the author's taste, not the agent's behavior. Patching each complaint with a new MUST overfits to a handful of prompts and produces brittle, bloated instructions.

Sources: Anthropic Agent Skills docs; Anthropic evaluation docs; Husain (2024); anthropics/skills skill-creator

## Steps

### 1. Capture intent and success criteria

What should the skill enable, when should it trigger, what output format, and what does "good" look like? If the workflow already happened in a conversation, extract steps, tools, and corrections from it.

### 2. Write 2–3 realistic test prompts

What a real user would type, with real files where relevant. Confirm them with the skill owner. Decide whether outputs are objectively checkable (transforms, extraction, fixed workflows) or subjective (style) — subjective skills lean on human review.

### 3. Run with-skill and baseline together

For each prompt, launch a run with the skill and a baseline in parallel — no skill for a new skill; the previous version for a revision. Record time and tokens.

### 4. Draft assertions while runs execute

Objective, checkable statements: "output is a .xlsx," "totals use formulas," "no placeholder text remains." Explain them to the owner in plain language.

### 5. Grade and review

Score assertions for both variants, aggregate pass rates, and show outputs side by side for human feedback. For "is the new version actually better?" questions, run a blind comparison: an independent judge sees both outputs unlabeled.

### 6. Read transcripts, not just outputs

Look for wasted steps the skill induced, misunderstood instructions, and helper code every run reinvented — bundle that as a script.

### 7. Revise by generalizing

- Fix the underlying understanding, not the specific example.
- Explain **why** a step matters instead of adding capitalized MUSTs.
- Remove instructions that aren't pulling their weight.
- If a problem persists, try a different framing or approach rather than more rules.

### 8. Repeat, then widen

Re-run all prompts (new iteration directory, same baseline) and compare to the previous iteration. Stop when feedback is empty, the owner is satisfied, or progress stalls; then expand the prompt set and check the description triggers (`optimize-skill-trigger-description`).

## Rules

- Always compare against a baseline.
- Judge the skill by outputs and transcripts, not by reading it.
- Assertions must be objectively checkable.
- Revisions generalize; no example-specific patches.
- Explain reasons; avoid rigid all-caps rules.
- Keep the prompt set fixed within an iteration series.

## Examples

**Report-generation skill (illustrative):** With-skill runs pass 6/9 assertions vs. baseline 4/9 — the skill helps, but transcripts show all three runs hand-writing the same chart helper. Bundling `scripts/build_chart.py` and pointing to it lifts pass rate and cuts turns.

**Overfitting avoided:** Owner complains a summary omitted dates. Instead of "ALWAYS include dates," the revision explains that readers use the summary to schedule follow-ups, so time-sensitive facts come first — which also fixes deadlines and meeting times in other prompts.

## Common Mistakes

- **No baseline**, so improvements are assumed.
- **Only reading final outputs**, missing wasted or harmful steps.
- **Patching each complaint** with a new MUST.
- **Changing prompts and the skill at once**, confounding results.
- **Jargon with non-technical owners** ("assertion", "JSON") without explanation.

## When NOT to Use

- The skill isn't being invoked at all — fix triggering with `optimize-skill-trigger-description`.
- Evaluating a model or LLM feature rather than a skill — use `write-eval-suite` or `apply-evaluation-driven-development`.
- The owner explicitly wants a quick draft without evaluation.
