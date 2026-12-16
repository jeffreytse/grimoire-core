---
name: review-engineering-plan
description: Use when a feature plan, design doc, or RFC is ready for engineering review before coding — to lock in architecture, data flow, failure modes, edge states, tests, and observability — especially when an AI agent wrote the plan or will implement it, and gaps found now are far cheaper than gaps found in code.
source: Google design-doc practice ("Design Docs at Google", Malte Ubl, 2020); Michael Nygard, "Release It!" (2nd ed., 2018) — failure modes and stability patterns; Gary Klein, premortem (HBR, 2007); Amazon operational readiness reviews; garrytan/gstack plan-eng-review and plan-ceo-review (MIT)
tags: [design-review, architecture-review, failure-modes, edge-cases, technical-planning, rfc]
related: [write-tech-spec, apply-premortem, apply-adversarial-design-review, design-system-architecture, review-plan-scope-ambition]
---

# Review Engineering Plan

Before any code, challenge the plan's scope and reuse of existing code, then walk it section by section — architecture and data flow, every error path with its handler and user-visible result, edge states (empty, nil, slow, double-submit, stale, back button), tests, and observability — and record every deferral explicitly.

## Why This Is Best Practice

**Adopted by:** Google design docs and their review are a core engineering ritual; Amazon requires operational readiness reviews; Nygard's *Release It!* catalogs failure modes that design reviews should anticipate; Klein's premortem surfaces risks before commitment. gstack's `/plan-eng-review` codifies these as prime directives for plan review.
**Impact:** Design flaws found in review cost a fraction of those found in production. Naming each error's trigger, handler, and user result eliminates silent failures; requiring dashboards and alerts as launch scope prevents blind launches.
**Why best:** The alternatives — reviewing only code, or approving plans on the happy path — miss failure handling and operability until too late. A structured plan review makes them explicit while change is cheap.

Sources: Ubl, "Design Docs at Google" (2020); Nygard, *Release It!* (2018); Klein, "Performing a Project Premortem" (HBR, 2007); garrytan/gstack

## Steps

### 1. Scope challenge

Is this the right problem? What existing code already does part of it? Is there a smaller version? Record the agreed scope.

### 2. Architecture and data flow

Components, ownership, data flow, state machines — with a diagram for any new flow. Check coupling and one-way-door decisions (`apply-one-way-two-way-door-test`).

### 3. Failure modes

For each external call and step: error class, trigger, handler, what the user sees, and the test. Flag catch-alls and silent failures; trace happy, nil, empty/zero, and upstream-error paths.

### 4. Edge states and interactions

Double clicks, navigation mid-request, slow networks, stale data, concurrency, retries and idempotency, large inputs.

### 5. Tests

Which behaviors at which level (`design-test-pyramid`); what proves the feature works.

### 6. Operability

Logs, metrics, alerts, dashboards, runbook, rollout and rollback — as launch scope, not follow-ups.

### 7. Record decisions and deferrals

Every deferred item goes into a tracked list with an owner.

## Rules

- Review before code.
- Every error path names handler, user result, and test.
- Diagrams for new flows and state.
- Observability is launch scope.
- Deferrals are written down.

## Examples

**Bulk invoice export plan:** Review found no handling for partial failures in the PDF service, no idempotency on retries (duplicate emails), and no progress state if the user navigates away. Plan updated with a job table, per-item status, retry keys, and an alert on failure rate; email digest deferred with an owner.

## Common Mistakes

- **Happy-path-only review.**
- **Catch-all error handling** accepted.
- **Monitoring as a follow-up.**
- **Unrecorded deferrals.**
- **Reviewing a plan that is really code.**

## When NOT to Use

- Reviewing a code diff — use `review-pull-request`.
- Questioning whether the plan is ambitious enough — use `review-plan-scope-ambition`.
- Writing the plan itself — use `write-tech-spec`.
