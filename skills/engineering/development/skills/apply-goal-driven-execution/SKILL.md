---
name: apply-goal-driven-execution
description: Use when a coding task is phrased as an instruction with no checkable finish line — "add validation," "fix the bug," "make it faster," "refactor X" — especially for an AI coding agent that must loop on its own, and you need to turn it into verifiable success criteria with a check after each step.
source: Andrej Karpathy, post on LLM coding pitfalls (X, January 2026) — give success criteria rather than step-by-step instructions; multica-ai/andrej-karpathy-skills "Goal-Driven Execution" (MIT); Kent Beck, "Test-Driven Development by Example" (2002); Anthropic, "Claude Code best practices" (2025) — give the agent a target to iterate against
tags: [success-criteria, verification, ai-coding-agents, test-first, planning, agentic-loops]
related: [apply-test-driven-development, apply-evidence-before-completion, design-agentic-workflow, apply-assumption-surfacing, apply-surgical-code-changes]
---

# Apply Goal-Driven Execution

Turn each task into a goal you can check — a failing test to make pass, a metric to hit, an output to match — write a short plan with a verification step per step, then loop until the checks pass instead of stopping when the code "looks right."

## Why This Is Best Practice

**Adopted by:** Test-driven development (Beck) makes the failing test the definition of done; Anthropic's Claude Code guidance recommends giving agents tests, screenshots, or expected outputs to iterate against; Karpathy observed that LLMs are very good at looping until they meet a specific goal, so the leverage is in stating the goal, not the steps.
**Impact:** With a verifiable target, an agent can test, fail, fix, and retry without a human in the loop; without one, "make it work" requires repeated clarification and ends with unverified claims of success. Reproducing a bug as a test first also proves the fix addresses the real cause.
**Why best:** The alternatives — step-by-step instructions with no check, or a single check at the end — either micromanage or discover failure too late. Criteria plus per-step verification give autonomy with early feedback.

Sources: Karpathy (2026); multica-ai/andrej-karpathy-skills; Beck, *Test-Driven Development by Example* (2002); Anthropic, "Claude Code: Best practices for agentic coding" (2025)

## Steps

### 1. Convert the instruction into a checkable goal

| Instruction | Verifiable goal |
|-------------|-----------------|
| Add validation | Tests for each invalid input fail, then pass |
| Fix the bug | A test reproduces it, then passes after the fix |
| Refactor X | Same tests pass before and after; behavior unchanged |
| Make it faster | p95 latency of endpoint < 200ms on the benchmark |
| Match the design | Screenshot matches the mock at stated breakpoints |

### 2. Confirm the criteria if they're not obvious

If you had to choose a threshold or interpretation, state it (`apply-assumption-surfacing`).

### 3. Write a brief plan with checks

```
1. Write failing test for empty email → verify: test fails for the right reason
2. Add validation in signup handler → verify: test passes, others still pass
3. Add error message to form → verify: screenshot shows message
```

### 4. Execute step by step, checking each

Run the check after every step. Don't move on with a failing check.

### 5. Loop until the goal is met

On failure, diagnose, adjust, re-run. If stuck after several attempts, stop and report what you tried.

### 6. Report with evidence

Show the passing check output, not "should work" (`apply-evidence-before-completion`).

## Rules

- No task starts without a checkable definition of done.
- Each plan step has its own verification.
- Reproduce bugs before fixing them.
- Don't advance past a failing check.
- Report results with fresh evidence.

## Examples

**Flaky sort bug:** Instead of immediately changing sort logic, the agent writes a test that runs the sort 10 times with equal keys — it fails intermittently. Switching to a stable sort makes it pass consistently; the test stays as a regression guard.

**Rate limiting:** Instead of a 300-line Redis-based system in one commit, the goal becomes "the 101st request in a minute from one IP returns 429." Step 1 in-memory limiter + test; step 2 shared store only after the test passes and multi-instance deployment requires it.

## Common Mistakes

- **Vague finish lines** — "make it work."
- **Fixing before reproducing.**
- **Checking only at the end** of a long multi-step change.
- **Weakening the test** to make it pass.
- **Claiming success without running the check.**

## When NOT to Use

- Exploratory research where the goal is to learn, not to meet a target.
- One-line, obviously correct edits.
- Designing a full agent system's control loop — use `design-agentic-workflow`.
