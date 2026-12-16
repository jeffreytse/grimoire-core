---
name: apply-self-refine-loop
description: Use when an AI agent's first draft of code, analysis, or writing is usually close but not right and you want it to critique and revise its own output before handing it over — or when a self-review step exists but rubber-stamps everything, loops forever, or "fixes" correct answers into wrong ones.
source: Aman Madaan et al., "Self-Refine — Iterative Refinement with Self-Feedback" (NeurIPS 2023); Noah Shinn et al., "Reflexion — Language Agents with Verbal Reinforcement Learning" (NeurIPS 2023); Jie Huang et al., "Large Language Models Cannot Self-Correct Reasoning Yet" (ICLR 2024); Zhibin Gou et al., "CRITIC — Large Language Models Can Self-Correct with Tool-Interactive Critiquing" (ICLR 2024); NeoLabHQ/context-engineering-kit reflect, critique (GPL-3.0)
tags: [self-refinement, self-critique, ai-agents, output-quality, verification, iterative-improvement]
related: [apply-deterministic-verifier-chain, design-llm-judge-evaluator, validate-llm-output, apply-verification-status-reporting, apply-adversarial-design-review]
---

# Apply a Self-Refine Loop

Have the model generate, critique against explicit criteria grounded in external checks (tests, tools, sources), and revise — for a bounded number of rounds, only when the critique finds a concrete, evidenced problem — so revision improves output instead of churning it.

## Why This Is Best Practice

**Adopted by:** Self-Refine showed that generate → feedback → refine with the same model improves output on many tasks; Reflexion added memory of past failures for agents; CRITIC showed critiques grounded in tool results (search, code execution) are far more reliable. Coding agents (Claude Code, Codex, Cursor) routinely run tests and linters and revise before reporting.
**Impact:** Huang et al. found that *intrinsic* self-correction — the model re-judging its own reasoning with no external signal — often fails to improve and can turn correct answers into wrong ones. The benefit comes from feedback that carries new information: a failing test, a missing requirement, a source that contradicts a claim.
**Why best:** One-shot output ships first-draft defects; unbounded "are you sure?" loops waste tokens and degrade correct work. A bounded loop driven by explicit criteria and external evidence keeps the gains and avoids the churn.

Sources: Madaan et al. (2023); Shinn et al. (2023); Huang et al. (2024); Gou et al. (2024)

## Steps

### 1. Triage whether to refine

Trivial or low-stakes output → skip. Substantive output (code changes, analysis others will act on, long documents) → refine. High-stakes → refine plus an independent reviewer (fresh context or different model).

### 2. Write the criteria before critiquing

From the task: requirements checklist, correctness checks, constraints (style, scope, length), and known failure modes for this kind of output. Generic "is this good?" critiques find nothing useful.

### 3. Gather external evidence first

Run tests, type checks, linters, the code itself, or look up claimed facts. Use those results as the primary feedback. Intrinsic review is secondary.

### 4. Critique specifically

For each criterion: pass / fail, with evidence (line, quote, failing output). List concrete issues with a proposed fix and priority. Check specifically for unverified claims (performance numbers, API behavior, "best practice" assertions) and for whether an existing library or pattern already solves what was hand-written.

### 5. Decide: refine or stop

Refine only for issues backed by evidence. If the critique finds nothing concrete, stop — don't revise for the sake of it.

### 6. Revise and re-verify

Address issues in priority order, then re-run the same checks. Confirm fixes didn't break what previously passed.

### 7. Bound the loop

Cap rounds (2–3 is typical). If issues persist after the cap, report them as open rather than looping.

## Rules

- Critique against written criteria, not general impressions.
- External checks (tests, tools, sources) outrank the model's self-assessment.
- Revise only for evidenced problems; "no issues found" ends the loop.
- Re-run all checks after every revision.
- Cap the number of rounds; report remaining issues honestly.
- For high-stakes work, add a reviewer that didn't write the output.

## Examples

**Code change:** Draft passes the new unit test. Critique against criteria: "handles empty input?" — writes a quick test; it fails. Revision adds the guard; all tests pass; round 2 critique finds nothing evidenced → stop.

**Analysis:** A report claims "Postgres is 3× faster than MySQL for this workload." The critique flags the claim as unverified; no benchmark exists in the sources. The revision replaces it with a qualified statement and a suggested benchmark.

**Churn avoided:** For an arithmetic answer that was already correct, a "double-check your answer" loop without new evidence changed it to a wrong one. Requiring evidence (recompute with code) before any change prevented the regression.

## Common Mistakes

- **Intrinsic-only review** — "review your answer" with no tests or sources.
- **Vague criteria** that make every critique pass.
- **Unbounded loops** that rewrite good output.
- **Changing correct answers** because the critique "felt" unsure.
- **Skipping re-verification** after revising.

## When NOT to Use

- Trivial outputs where a review costs more than an error.
- Verification can be fully automated — rely on the checks (`apply-deterministic-verifier-chain`).
- Grading many outputs at scale — use `design-llm-judge-evaluator`.
