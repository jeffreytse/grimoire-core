---
name: audit-ci-pipeline-performance
description: Use when CI is slow, flaky, or expensive — pull requests wait a long time for checks, runner minutes or bills jump, caches miss, jobs queue, or nobody knows which job is on the critical path — and you need an evidence-based audit before changing workflows.
source: Jez Humble & David Farley, "Continuous Delivery" (2010) — fast commit stage; DORA, "Accelerate" (2018) — lead time; GitHub Actions documentation — caching, concurrency, larger runners, billing; Google, "Software Engineering at Google" (2020) ch. 23 Continuous Integration; garrytan/gstack ci-audit (MIT)
tags: [ci-cd, build-performance, critical-path, ci-cost, caching, developer-productivity]
related: [design-ci-pipeline, fix-flaky-test, design-test-pyramid, optimize-cloud-spend, audit-code-health-trend]
---

# Audit CI Pipeline Performance

Measure real pipeline runs over a recent window, find the critical path that gates pull requests, then check caching, concurrency, runner sizing, and redundant work — report findings with evidence first and change workflows only after agreement.

## Why This Is Best Practice

**Adopted by:** Continuous Delivery treats a fast commit stage (minutes, not hours) as essential; Google's CI practice emphasizes fast presubmit and hermetic caching; DORA ties short lead time for changes to delivery performance. GitHub Actions documents caching, concurrency groups, and path filters for exactly these problems. gstack's `/ci-audit` packages the checks as a report-only audit.
**Impact:** Slow checks cost every engineer on every PR and encourage batching and context switching. Most speedups come from a few jobs on the critical path; optimizing off-path jobs saves money but not wait time.
**Why best:** The alternatives — buying bigger runners for everything or tweaking YAML by intuition — raise cost without shortening the path PRs wait on. Measuring first targets the jobs that actually gate merges.

Sources: Humble & Farley (2010); Forsgren, Humble & Kim (2018); GitHub Actions docs; Winters et al. (2020); garrytan/gstack

## Steps

### 1. Collect a window of runs

Last ~2 weeks of PR runs: per-job duration, queue time, result, runner type, and minutes billed.

### 2. Find the critical path

The chain of dependent jobs that determines time-to-green for a PR. Rank by p50 and p90 contribution.

### 3. Check speed levers on the path

- Dependency and build caches (hit rate, key correctness)
- Parallelism and test sharding
- Path filters so unrelated changes skip jobs
- Redundant setup repeated per job
- Serial `needs:` chains that could run in parallel

### 4. Check cost and reliability

Week-over-week minute jumps, oversized runners for light jobs, canceled-superseded runs (missing concurrency groups), retries hiding flaky tests (`fix-flaky-test`), stale caches.

### 5. Report with evidence

Each finding: job, metric, evidence (run links or numbers), estimated saving in minutes or money, and the fix.

### 6. Apply agreed fixes and re-measure

Change one lever at a time; compare the next window to the baseline.

## Rules

- Report-only until changes are approved.
- Optimize the critical path for speed; off-path for cost.
- Use percentiles, not single runs.
- Every finding cites evidence.
- Re-measure after each change.

## Examples

**Monorepo with 28-minute PR checks:** Critical path was install → build → e2e. Cache key included a timestamp (0% hits); e2e ran on docs-only changes; no concurrency group, so superseded runs kept going. Fixes cut p50 to 11 minutes and runner minutes by about 40%.

## Common Mistakes

- **Bigger runners everywhere.**
- **Optimizing jobs off the critical path** for speed.
- **Judging from one run.**
- **Retries masking flaky tests.**
- **Changing many levers at once.**

## When NOT to Use

- Designing a new pipeline — use `design-ci-pipeline`.
- Securing the pipeline — use `design-cicd-pipeline-security`.
- A single failing build — debug it directly.
