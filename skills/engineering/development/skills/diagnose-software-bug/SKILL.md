---
name: diagnose-software-bug
description: Use when facing a bug, failing test, crash, or unexpected behavior — by hand or with an AI coding agent — and the instinct is to try a quick fix, add a guard, or change things until the symptom disappears, before anyone knows what actually causes it.
source: Andreas Zeller, "Why Programs Fail — A Guide to Systematic Debugging" (2nd ed., 2009); David J. Agans, "Debugging — The 9 Indispensable Rules" (2002); obra/superpowers (systematic-debugging) and Matt Pocock skills (diagnosing-bugs), MIT
tags: [debugging, root-cause-analysis, scientific-debugging, bug-reproduction, regression-testing, ai-coding-agents]
related: [apply-hypothesis-driven-debugging, write-regression-test, apply-five-whys, diagnose-frontend-bug-with-devtools, apply-verification-status-reporting, apply-change-impact-analysis]
---

# Diagnose Software Bug

Find the root cause before fixing anything: reproduce the failure, gather evidence, compare with what works, test one hypothesis at a time, then fix at the source with a regression test.

## Why This Is Best Practice

**Adopted by:** Zeller's scientific-debugging method (observe, hypothesize, predict, experiment) is taught in university software engineering courses and underlies tools such as delta debugging and `git bisect`; Agans's nine rules ("make it fail," "quit thinking and look," "change one thing at a time") are a standard practitioner reference. AI coding-agent collections (obra's Superpowers systematic-debugging, Matt Pocock's diagnosing-bugs) enforce the same rule: no fix without root-cause investigation.
**Impact:** Zeller shows that systematic hypothesis testing converges on causes reliably, while unsystematic "trial and error" fixes often mask symptoms and introduce new defects. Fixing symptoms instead of causes leaves the defect to resurface elsewhere; a regression test written from the reproduction prevents recurrence.
**Why best:** The alternatives — guess-and-check edits, adding defensive guards, or changing several things at once — may make the symptom disappear without explaining it, so the real defect survives. A disciplined loop is usually faster overall because each step narrows the search.

Sources: Zeller, "Why Programs Fail" (Morgan Kaufmann, 2009); Agans, "Debugging: The 9 Indispensable Rules for Finding Even the Most Elusive Software and Hardware Problems" (AMACOM, 2002); obra/superpowers `systematic-debugging`; mattpocock/skills `diagnosing-bugs`

## Steps

### 1. Read the evidence you already have

Read the full error message, stack trace and logs carefully — line numbers, error codes, the first error rather than the last. Note exact inputs and environment.

### 2. Reproduce consistently

Get a reliable reproduction, ideally a failing automated test or minimal script. If it's intermittent, capture timing, data and environment until it reproduces. No reproduction, no confident fix.

### 3. Check what changed

Look at recent commits, dependency updates, config and data changes. If a known-good version exists, use `git bisect` to find the change that introduced the bug.

### 4. Gather evidence across components

In multi-component systems, add logging or inspect inputs and outputs at each boundary (client, API, service, database) to find where data first goes wrong. Trace backwards from the symptom to the first incorrect value.

### 5. Compare with what works

Find a working example — a similar feature, an earlier version, a passing test — and list the differences. The cause is usually in the difference.

### 6. Test one hypothesis at a time

State a specific hypothesis ("the cache returns stale data after the TTL change"), predict what you'd observe if true, and run the smallest experiment that distinguishes it. Change one thing at a time. If two or more fixes fail on the same premise, test the premise itself (`apply-hypothesis-driven-debugging`).

### 7. Fix the root cause and lock it in

Write a regression test that fails for the bug (`write-regression-test`), fix the cause at the first place things go wrong (not a guard downstream), confirm the test passes and the original reproduction no longer fails, and run the wider test suite. Report what you verified (`apply-verification-status-reporting`).

## Rules

- No fix before the root cause is identified.
- Reproduce first; prefer an automated failing test.
- Change one variable per experiment.
- Fix where the error originates, not where it shows up.
- Add a regression test for every fixed bug.
- After repeated failed fixes, question the shared assumption.

## Examples

**"Order totals occasionally off by a cent":** The error isn't thrown, so the evidence is data: 0.3% of orders. Reproduction: a test with three items at prices ending in .335 fails. Recent changes: a refactor moved rounding from the order total to each line item. Comparison with the old version confirms the difference. Hypothesis: per-line rounding accumulates error — predicted mismatch reproduced exactly. Fix: round once at the total, using decimal arithmetic; regression test added; full suite passes.

## Common Mistakes

- **Fix first, understand later:** symptoms masked, cause remains.
- **Shotgun changes:** several edits at once, no idea which mattered.
- **Ignoring the error message:** the answer was in line one.
- **Guards as fixes:** `if (x == null) return` hiding why x is null.
- **No regression test:** the bug returns.

## When NOT to Use

- Production emergencies where mitigation (rollback, feature flag off) must come first — mitigate, then diagnose.
- Browser-specific front-end issues — combine with `diagnose-frontend-bug-with-devtools`.
- Organizational or process problems — use `apply-five-whys`.
