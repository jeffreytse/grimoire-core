---
name: plan-pull-request-landing-order
description: Use when many pull requests are open at once — stacked PRs, agent-generated PRs, a backlog before a release — and it's unclear which can land now, which are blocked and on whom, and in what order to merge them to avoid conflicts and wasted rebases.
source: GitHub documentation, "Managing a merge queue"; Google, "Software Engineering at Google" (2020) ch. 19 Critique and code review velocity; Chromium and Bors/Homu merge-queue practice; DORA, "Accelerate" (2018) — lead time for changes; garrytan/gstack merge-queue (MIT)
tags: [pull-requests, merge-queue, code-review-flow, dependency-ordering, lead-time, release-management]
related: [review-pull-request, review-stale-pull-request, apply-trunk-based-development, apply-small-batch-delivery, audit-ci-pipeline-performance]
---

# Plan Pull Request Landing Order

Inventory open pull requests, classify each as land-now, finish-next (with the single action and person that unblocks it), or follow-up, order them by dependency so each lands on a fresh base, and measure how long PRs wait between ready and landed.

## Why This Is Best Practice

**Adopted by:** GitHub merge queues, Bors, and Chromium's commit queue serialize merges to keep the main branch green; Google tracks code review latency as a key productivity signal; DORA links short lead time to delivery performance. gstack's `/merge-queue` produces a read-only landing plan.
**Impact:** Unordered merging causes repeated rebases, semantic conflicts, and broken main. Naming one blocker and owner per PR turns a stale list into actions; measuring wait time exposes review bottlenecks.
**Why best:** The alternatives — merging whatever is green first, or periodic "PR cleanup days" — create churn and leave blocked PRs aging. A dependency-ordered plan with named owners keeps flow steady.

Sources: GitHub merge queue docs; Winters et al. (2020); Forsgren et al. (2018); garrytan/gstack

## Steps

### 1. Inventory

For each open PR: base, dependencies (stacked on another PR?), CI state, review state, conflicts, age, and head SHA.

### 2. Classify

| Bucket | Meaning |
|--------|---------|
| Land now | Approved, green, no unmet dependency (eligible is not consent — confirm) |
| Finish next | One action unblocks it — name the action, the person, and the evidence link |
| Follow up | Waiting on CI, intentional holds, external dependencies |

### 3. Order by dependency

Build layers: PRs with no dependencies first, then their dependents; flag cycles. Within a layer, land smaller and older PRs first.

### 4. Land serially on a fresh base

Each merge pins the reviewed head commit; re-run checks against the updated base (or use a merge queue).

### 5. Measure flow

Median and p90 time from "ready" to "landed," and ages of open PRs. Unknown data stays unknown.

## Rules

- Read-only planning; merging needs explicit approval.
- One blocker, one owner per finish-next PR.
- Dependencies before dependents.
- Merge the commit that was reviewed.
- Track ready-to-landed time.

## Examples

**Release week, 23 open PRs:** 6 land now, 9 finish next (4 waiting on one reviewer — reassigned), 8 follow up. Dependency layers revealed a 3-PR stack landing out of order would conflict. Landing order executed with a merge queue; p90 wait fell from 4 days to 1.

## Common Mistakes

- **Merging green PRs in random order.**
- **Vague blockers** ("needs work") without an owner.
- **Merging a head that changed after review.**
- **Ignoring stacked dependencies.**
- **No flow metrics.**

## When NOT to Use

- Reviewing a PR's content — use `review-pull-request`.
- Deciding whether an old PR is still worth landing — use `review-stale-pull-request`.
- Single-PR repos.
