---
name: apply-evidence-before-completion
description: Use when about to say work is done, fixed, or passing — before committing, opening a PR, closing a ticket, or reporting back — especially as an AI agent or when relying on a subagent's report, and the claim rests on memory, an earlier run, or "it should work" rather than a fresh check run just now.
source: obra/superpowers (verification-before-completion), MIT; pstack (principle-prove-it-works), MIT; Google SRE book, "Testing for Reliability"; Anthropic, Claude Code best practices — give the agent a way to verify its work
tags: [verification, definition-of-done, test-evidence, ai-coding-agents, honesty, quality-gate]
related: [apply-verification-status-reporting, apply-test-driven-development, diagnose-software-bug, resolve-development-branch, apply-subagent-driven-development, write-pull-request-description]
---

# Apply Evidence Before Completion

Before claiming anything is complete, identify the command or check that proves it, run it fresh, read the full output, and make only the claim that output supports.

## Why This Is Best Practice

**Adopted by:** "Definition of done" with passing tests and CI is standard agile and DevOps practice; Anthropic's Claude Code guidance stresses giving agents a way to verify their own work (tests, screenshots, expected outputs). Agent-skill collections make it an explicit gate: obra's Superpowers verification-before-completion ("evidence before claims") and pstack's "prove it works" (verify the real artifact, not a proxy).
**Impact:** AI coding agents and humans under time pressure both report success based on intent or stale results; unverified "done" claims lead to broken builds, reopened tickets and lost trust. A fresh check run immediately before the claim catches regressions introduced by the last change, which earlier runs cannot show.
**Why best:** The alternatives — trusting memory, an earlier test run, a subagent's summary, or "the change looks right" — certify what was intended, not what exists. Running the check and reading its output certifies the actual state.

Sources: obra/superpowers `verification-before-completion`; backnotprop/pstack `principle-prove-it-works`; Beyer et al., "Site Reliability Engineering" (2016), ch. 17; Anthropic, "Claude Code: Best practices for agentic coding" (2025)

## Steps

### 1. Name the claim and its proof

What exactly will you claim ("bug fixed," "tests pass," "build succeeds," "requirement met")? Which command or check proves it (test suite, build, lint, reproduction script, screenshot, query)?

### 2. Run it fresh

Run the full check now, after the last change — not an earlier run, not a subset unless the claim is limited to that subset.

### 3. Read the whole output

Check exit codes, counts (tests run, passed, skipped), warnings and errors. "0 failures" with "0 tests run" is not a pass.

### 4. Verify against the requirement, not a proxy

For bugs, re-run the original reproduction. For features, check each acceptance criterion against the real artifact (run the feature, read the actual value, inspect the diff). For regression tests, confirm the test fails without the fix and passes with it.

### 5. Verify delegated work

When a subagent or teammate reports success, check the evidence yourself — inspect the diff and re-run the check — before reporting it as done.

### 6. Claim exactly what was verified

State what was run and what it showed; label anything not run as unverified (`apply-verification-status-reporting`). If the check fails, report the failure — don't claim partial success as success.

## Rules

- No completion claim without a fresh run of the proving check.
- Read the full output, including counts and warnings.
- Verify against the original requirement or reproduction.
- Re-verify delegated work before passing it on.
- Claim only what the evidence shows; label the rest unverified.
- Never weaken a check to make it pass.

## Examples

**Agent finishing a bug fix:** Before replying "fixed," it runs the regression test (fails on the old commit, passes now), re-runs the original reproduction script (correct output), and runs the full suite: "312 passed, 0 failed, 2 skipped (pre-existing, flaky network tests)." The report quotes those results and notes the two skipped tests as unverified.

## Common Mistakes

- **"Should work now":** a claim with no run behind it.
- **Stale results:** tests passed before the last edit.
- **Partial runs reported as full.**
- **Trusting a subagent's summary.**
- **Misreading output:** zero tests run counted as passing.

## When NOT to Use

- Purely exploratory notes where no completion claim is made.
- Formatting how results are reported — see `apply-verification-status-reporting`.
- Designing the test suite itself — use test strategy skills.
