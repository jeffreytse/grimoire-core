---
name: diagnose-ci-failure
description: Use when a pull request or main-branch CI check goes red and the temptation is to re-run it until it passes, push speculative fixes, or skim the last lines of a huge log — instead of locating the first real error, classifying the failure, reproducing it locally, and fixing the cause.
source: Jez Humble & David Farley, "Continuous Delivery" (2010) — stop the line when the build breaks; Martin Fowler, "Continuous Integration" (martinfowler.com, 2006/2024) — fix broken builds immediately; Google Testing Blog, "Flaky Tests at Google and How We Mitigate Them" (2016); GitHub Docs, "Using workflow run logs" and "Re-running workflows and jobs"; openai/skills gh-fix-ci (Apache-2.0)
tags: [continuous-integration, ci-failure, build-logs, debugging, pull-requests, github-actions]
related: [diagnose-software-bug, fix-flaky-test, design-ci-pipeline, audit-ci-pipeline-performance, write-regression-test, apply-verification-status-reporting]
---

# Diagnose CI Failure

Identify exactly which check failed, extract the first causal error from its log, classify the failure before touching code, reproduce it locally, propose a scoped fix, and confirm with a fresh CI run.

## Why This Is Best Practice

**Adopted by:** Continuous Integration as described by Fowler and by Humble & Farley treats a broken build as the team's top priority ("stop the line"); GitHub, GitLab, and Buildkite all expose per-job logs, re-run controls, and step annotations to support exactly this triage loop.
**Impact:** A red build blocks every downstream merge and erodes trust in CI. Blind re-runs hide real regressions and make flakiness invisible; speculative fix pushes burn CI minutes and reviewer attention. A short classification step routes each failure to the right fix — code, test, environment, or flake — on the first attempt.
**Why best:** The alternatives — "retry until green", fixing the last error printed rather than the first, or editing the workflow to skip the failing step — each trade a fast-looking result for a hidden defect or a weakened safety net.

Sources: Humble & Farley, *Continuous Delivery* (2010); Fowler, "Continuous Integration"; Google Testing Blog (2016) on flaky tests; GitHub Actions documentation

## Steps

### 1. Pin down what failed

List the checks for the PR or commit and record, for each failure: check name, workflow/job, run URL, commit SHA, and whether it is required. Note checks from external providers separately — report their URL rather than guessing at their internals.

### 2. Get the full log of the failing job

Download the job log (not just the summary annotation). If the run is still in progress, fetch the individual job's log. If logs are missing or expired, say so explicitly rather than inferring.

### 3. Find the first causal error

Search upward from the failure marker for the *first* error, not the last: compiler errors, the first failing test's assertion and stack trace, a non-zero exit from a setup step, an OOM kill, or a timeout. Later errors are usually cascades. Extract a short snippet (the error plus ~20 lines of context).

### 4. Classify before fixing

| Class | Signals | Route |
|-------|---------|-------|
| Code regression | Fails consistently; touches code changed in this PR | Fix the code |
| Test defect | Assertion outdated by an intended change | Update the test, with justification |
| Flaky | Passes on re-run at the same SHA; timing, ordering, network | `fix-flaky-test`; quarantine with a ticket, never silent retry |
| Environment/infra | Runner image change, dependency registry down, cache corruption, expired secret | Pin versions, fix workflow config, or escalate |
| Main already broken | Same failure on the base branch | Fix or revert on main first; don't patch in an unrelated PR |

Check the base branch's latest run and the job's history before deciding. A single re-run is a *diagnostic* (is it deterministic?), not a fix.

### 5. Reproduce locally

Run the same command the job runs (copy it from the workflow file) with the same runtime versions, env vars, and flags (e.g., `CI=true`, locked dependencies, same test shard). If it does not reproduce, diff the environments: OS, tool versions, timezone/locale, parallelism, available memory.

### 6. Propose a scoped fix plan

State: failing check, root cause with log evidence, the minimal change, and how it will be verified. When working for someone else (or as an agent), get approval before changing workflow files, test expectations, or anything outside the PR's scope.

### 7. Fix and verify

Apply the smallest change that addresses the cause. Run the failing command locally until green, then push and watch the same check. Add a regression test when the failure revealed an untested path.

### 8. Report

Summarize per check: cause, fix, evidence (local run + new CI run URL). List anything not fixed — external checks, suspected flakes with tickets — explicitly.

## Rules

- Read the first error, not the last.
- Classify before editing; one re-run is diagnosis, not remedy.
- Never disable, skip, or loosen a check to get green without an explicit, recorded decision.
- Reproduce with the CI command and environment, not an approximation.
- Keep the fix inside the PR's scope; fix broken main separately.
- Done means the same check is green on a new run.

## Examples

**Type-check failure after a dependency bump:** `tsc` job red. First error: `Property 'signal' does not exist on type 'RequestInit'` in `api/client.ts`. Base branch green → regression from this PR's `@types/node` bump. Reproduced with `npm ci && npm run typecheck`. Fix: narrow the import to the DOM lib type; re-run green.

**"Random" test failure:** `integration (shard 3)` fails on `test_order_totals`; re-run at the same SHA passes. Job history shows 4 failures in 2 weeks, all when run after `test_discount_cache`. Classified as flaky (shared state). Opened a ticket, fixed the leaked cache via `fix-flaky-test`; did not add a retry.

## Common Mistakes

- **Retry until green** — buries real intermittent bugs.
- **Fixing the last error in the log** — usually a cascade of the first.
- **Local repro with different versions** — "works on my machine" proves nothing.
- **Editing the workflow to skip the failing step** — removes the safety net.
- **Patching a main-branch breakage inside an unrelated PR** — mixes concerns and hides the real fix.
- **Declaring done after a local pass** — CI is the arbiter.

## When NOT to Use

- Designing or restructuring a pipeline — use `design-ci-pipeline`.
- Slow but passing pipelines — use `audit-ci-pipeline-performance`.
- A known flaky test already isolated — go straight to `fix-flaky-test`.
- A bug found outside CI — use `diagnose-software-bug`.
