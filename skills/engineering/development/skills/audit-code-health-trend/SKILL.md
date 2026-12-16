---
name: audit-code-health-trend
description: Use when you want a repeatable read on codebase quality over time — type errors, lint findings, failing tests, dead code, shell-script issues — because quality is drifting silently, a cleanup needs a before/after measure, or you want one score per run without re-arguing what to check.
source: Google, "Software Engineering at Google" (2020) ch. 20 Static Analysis; SonarSource quality model documentation; Knip (dead-code detection) and ShellCheck documentation; Martin Fowler, "TechnicalDebt" (martinfowler.com); garrytan/gstack health (MIT)
tags: [code-quality, technical-debt, static-analysis, quality-metrics, trend-analysis, dashboards]
related: [write-quality-constraints-contract, audit-ci-pipeline-performance, refactor-for-simplicity, audit-test-suite-value, apply-evidence-before-completion]
---

# Audit Code Health Trend

Run the project's own quality tools (type checker, linter, tests, dead-code and script checkers), convert each result to a category score, combine them into one weighted score in code, store each run, and compare only like-for-like runs to spot drift — reporting, not fixing.

## Why This Is Best Practice

**Adopted by:** Google runs static analysis continuously and tracks findings over time (Tricorder); SonarQube-style quality dashboards are standard in enterprises; gstack's `/health` provides a lightweight version that wraps existing tools.
**Impact:** Single snapshots hide direction; trends show whether debt is growing. Wrapping the project's own tools avoids debates about custom heuristics, and a stored history makes cleanup work measurable.
**Why best:** The alternatives — ad-hoc impressions or a new bespoke analyzer — are unrepeatable or disputed. Scoring existing tools consistently and tracking the trend is cheap and trusted.

Sources: Winters et al., *Software Engineering at Google* (2020); SonarSource docs; Knip and ShellCheck docs; Fowler, "TechnicalDebt"; garrytan/gstack

## Steps

### 1. Define the health stack

List the exact commands per category (e.g., `tsc --noEmit`, `eslint .`, test runner, `knip`, `shellcheck`). Record them in project docs so every run uses the same ones.

### 2. Run each tool independently

Capture output and exit codes; a tool that's unavailable is "skipped," not "failed."

### 3. Score each category

Map counts to 0–10 (e.g., 0 errors = 10, sliding down with count). Compute the weighted composite in code, redistributing weight only among categories actually scored.

### 4. Present the dashboard

Per-category score, raw counts, composite, and coverage (which categories ran).

### 5. Persist and compare

Append to a history file with date and commit. Compare only with prior runs that scored the same categories; flag drops and name the category responsible.

### 6. Recommend, don't fix

Top 3 improvements by score impact; the user decides what to fix.

## Rules

- Wrap the project's tools; don't substitute your own judgment.
- Same commands every run.
- Skipped ≠ failed; show coverage.
- Composite computed in code.
- Report-only.

## Examples

**Six-week trend:** Composite fell from 8.6 to 7.1. Like-for-like comparison isolated lint (41 → 212 warnings after a rule upgrade) and dead code (knip found 37 unused exports from a removed feature). Team scheduled one cleanup PR; next run 8.4.

## Common Mistakes

- **Comparing runs with different coverage.**
- **Counting a missing tool as failure.**
- **Hand-computed scores.**
- **Fixing during the audit.**
- **Custom metrics nobody trusts.**

## When NOT to Use

- Enforcing a quality bar on each change — use `write-quality-constraints-contract`.
- Deep review of one module's design — use code review.
- CI speed and cost — use `audit-ci-pipeline-performance`.
