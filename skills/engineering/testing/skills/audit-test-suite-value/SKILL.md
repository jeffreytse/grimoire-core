---
name: audit-test-suite-value
description: Use when a test suite has grown slow, brittle, or noisy — duplicate tests, assertion-free coverage probes, tests that grep source strings, tests pinning private call shapes, or production exports and wrappers that exist only so tests can reach them — and you need to find what to retire or merge without losing real protection.
source: Kent Beck, "Test Desiderata" (2019); Vladimir Khorikov, "Unit Testing Principles, Practices, and Patterns" (2020); Google, "Software Engineering at Google" (2020) ch. 12 Unit Testing — test behaviors not methods; mutation testing literature (PIT, Stryker); garrytan/gstack test-audit (MIT)
tags: [test-suite-maintenance, test-quality, refactoring-tests, technical-debt, dead-code, mutation-testing]
related: [apply-test-behavior-not-implementation, design-test-pyramid, fix-flaky-test, audit-code-health-trend, apply-surgical-code-changes]
---

# Audit Test Suite Value

Hold every test to a value bar — what behavior it protects, what credible regression makes it fail, why existing coverage doesn't already catch that, and whether it forces a test-only seam into production — then retain, merge, or retire tests in small approved batches, deleting test-only production code only when tools prove it unused.

## Why This Is Best Practice

**Adopted by:** Beck's Test Desiderata and Khorikov's four pillars (protection against regressions, resistance to refactoring, fast feedback, maintainability) are widely used criteria; Google's testing guidance favors behavior-focused tests over method-by-method tests. gstack's `/test-audit` applies them as a report-first sweep.
**Impact:** Low-value tests slow CI, break on harmless refactors, and keep dead production code alive. Retiring them reduces maintenance without reducing protection; requiring a credible failing regression for each test keeps the bar honest.
**Why best:** The alternatives — never deleting tests, or mass-deleting by coverage numbers — either accumulate drag or lose real protection. Evidence-based, batch-approved retirement keeps protection while cutting waste.

Sources: Beck, "Test Desiderata" (2019); Khorikov (2020); Winters et al. (2020); PIT/Stryker docs; garrytan/gstack

## Steps

### 1. Scope and budget

Pick paths; time-box discovery so the audit produces a report.

### 2. Pre-filter mechanically for suspects

- Assertion-free tests (coverage probes)
- Self-comparisons, identity copies
- Copied fixtures or export lists
- Source/string greps not tied to a declared contract
- Private helper or call-order tests duplicated by a boundary test
- Duplicate invocations of the same contract
- Tests whose only purpose keeps a test-only export alive
- Production code whose only callers are tests

### 3. Apply the value bar to each suspect

Retain with the contract it guards — or fill a retirement card: what it detects, the test that already covers it, non-test callers of anything it keeps alive.

### 4. Report in batches

Group retirements by area; ask approval one batch at a time.

### 5. Apply an approved batch

Delete or merge tests (prefer adding a row to a table-driven test over near-duplicates); remove test-only production code only when typecheck/dead-code tools agree; run owner and sibling tests; report LOC removed for tests and production separately.

### 6. Check protection held

Optionally run mutation testing on the area to confirm kill rate didn't fall.

## Rules

- Every kept test names the regression it catches.
- Retire only with evidence of equivalent coverage.
- Approved batches only.
- Test-only production seams are debt.
- Don't edit tests while a runner is active.

## Examples

**API service, 2,400 tests:** Audit flagged 310 suspects; 180 retired in 6 batches (duplicate serializer tests, snapshot greps of source), 40 merged into table-driven tests, 3 test-only exports removed. CI time −22%, mutation score unchanged.

## Common Mistakes

- **Deleting by coverage percentage.**
- **Mass deletion** without batches.
- **Keeping test-only exports** in production code.
- **Near-duplicate tests** instead of table rows.
- **No check** that protection held.

## When NOT to Use

- Flaky tests — use `fix-flaky-test`.
- Designing the test portfolio — use `design-test-pyramid`.
- Writing new tests for a feature — use `apply-test-behavior-not-implementation`.
