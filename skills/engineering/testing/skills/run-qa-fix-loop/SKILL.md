---
name: run-qa-fix-loop
description: Use when a web app, API, CLI, or background job needs a hands-on QA pass before release — exploring real flows, finding bugs, and fixing them — and you want each fix reproduced first, covered by a regression test, re-verified, and committed separately, with a hard stop when fixes start causing new problems.
source: James Bach & Cem Kaner, exploratory testing and session-based test management (2000s); ISTQB Foundation syllabus — severity and priority; Michael Feathers, "Working Effectively with Legacy Code" (2004); Kent Beck, "Test-Driven Development by Example" (2002); garrytan/gstack qa and qa-only (MIT)
tags: [exploratory-testing, qa, regression-testing, bug-triage, release-readiness, test-driven-fixes]
related: [apply-risk-based-qa-scaling, apply-hypothesis-driven-debugging, apply-test-driven-development, apply-goal-driven-execution, apply-evidence-before-completion]
---

# Run QA Fix Loop

Establish a baseline of the product's key flows, explore systematically to find bugs, triage them by severity, then for each bug in scope: reproduce it, write a failing regression test, fix, re-test, commit that fix alone — and stop to reassess if a fix regresses something or fixes stop converging.

## Why This Is Best Practice

**Adopted by:** Exploratory and session-based testing (Bach, Kaner) is widely used alongside automated suites to find what scripts miss; test-first bug fixing (Beck, Feathers) is standard in mature teams. gstack's `/qa` and `/qa-only` separate report-only passes from fix loops with severity tiers.
**Impact:** Reproducing before fixing prevents "fixes" for misdiagnosed bugs; regression tests stop the same bug returning; one commit per fix makes reverting a bad fix trivial. A stop rule prevents cascades where each fix breaks something else.
**Why best:** The alternatives — clicking around and patching on the fly, or filing bugs nobody reproduces — leave untested fixes and regressions. A disciplined loop gives verified fixes with evidence.

Sources: Bach, "Session-Based Test Management" (2000); Kaner, Bach & Pettichord, *Lessons Learned in Software Testing* (2002); ISTQB syllabus; Feathers (2004); Beck (2002); garrytan/gstack

## Steps

### 1. Choose the tier

Quick (critical + high), standard (+ medium), exhaustive (+ low/cosmetic). Or report-only when you must not change code.

### 2. Start clean and baseline

Clean working tree; record current behavior of key flows (screens, console, network, API responses) and the existing test results.

### 3. Explore in focused sessions

Charter per session ("checkout with saved cards and coupons"); vary inputs, states, roles, devices, slow networks, back/refresh, empty and huge data.

### 4. Triage

Each bug: severity, steps to reproduce, evidence (screenshot, log, request). Fix only what's in the chosen tier; the rest goes to the backlog.

### 5. Fix loop per bug

Reproduce → write a failing regression test → fix minimally → re-run the test and neighbors → commit that fix alone → classify (verified / best-effort / reverted).

### 6. Stop and evaluate

If a fix breaks something, revert only that fix and defer. If several fixes in a row don't converge, stop and report.

### 7. Final pass and report

Re-run the baseline flows; report fixed, deferred, and untested areas with evidence.

## Rules

- Reproduce before fixing.
- Regression test before the fix.
- One fix per commit.
- Revert a fix that regresses; don't stack patches.
- Report what wasn't tested.

## Examples

**Pre-release QA, standard tier:** 3 sessions found 11 bugs (2 high, 5 medium, 4 low). 7 fixed, each with a test and its own commit; one medium fix broke coupon stacking — reverted and deferred. Report listed 4 low bugs and untested Safari mobile.

## Common Mistakes

- **Fixing without reproducing.**
- **Fixes without regression tests.**
- **Bundling many fixes** in one commit.
- **Chasing cosmetic bugs** in a quick pass.
- **Claiming "QA done"** without listing gaps.

## When NOT to Use

- Deciding how much QA a change needs — use `apply-risk-based-qa-scaling`.
- Debugging one known bug — use `apply-hypothesis-driven-debugging`.
- Automated regression suite design — use `design-test-pyramid`.
