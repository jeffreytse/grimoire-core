---
name: audit-developer-experience
description: Use when a developer-facing product — API, SDK, CLI, platform, open-source library, internal tooling — has poor adoption, slow onboarding, or frequent support questions, or before launching one, and you need to measure the real path from discovery to first success and fix the friction.
source: Stripe and Twilio developer documentation practices; Google, "API Design Guide"; Abi Noda, Margaret-Anne Storey et al., "DevEx — What Actually Drives Productivity" (ACM Queue, 2023); garrytan/gstack devex-review and plan-devex-review (MIT)
tags: [developer-experience, api-usability, onboarding, documentation, error-messages, developer-tools]
related: [design-api, write-api-documentation, apply-api-first-design, write-readme, design-platform-engineering-model]
---

# Audit Developer Experience

Walk the real developer journey as a newcomer — discover, install, authenticate, first successful call, first real use case, debug an error, upgrade — timing each step and logging every point of friction, then score the journey and fix the biggest blockers to time-to-first-success.

## Why This Is Best Practice

**Adopted by:** Stripe and Twilio are known for optimizing time to first API call; Google's API Design Guide standardizes consistent resource naming and errors; the DevEx framework (Noda, Storey et al., 2023) identifies feedback loops, cognitive load, and flow as drivers of developer productivity. gstack's `/devex-review` performs a live journey audit.
**Impact:** Developers abandon tools that don't work quickly; every extra step, unclear error, or stale doc example costs adoption and creates support load. Timing the actual journey reveals friction that internal experts no longer notice.
**Why best:** The alternatives — reviewing docs in isolation or relying on feedback from power users — miss newcomer friction. A timed, end-to-end walkthrough measures what new developers actually experience.

Sources: Noda et al., "DevEx" (ACM Queue, 2023); Google API Design Guide; Stripe and Twilio docs; garrytan/gstack

## Steps

### 1. Define personas and the success moment

E.g., "backend developer integrates payments; success = test charge succeeds from their code."

### 2. Walk the journey fresh

Clean machine or container, no insider knowledge. Steps: discover → install → auth/keys → hello world → first real use case → trigger and debug an error → upgrade.

### 3. Time and log friction

Each step: minutes taken, blockers, unclear terms, copy-paste examples that fail, missing prerequisites, error messages that don't say what to do.

### 4. Check the core surfaces

| Surface | Check |
|---------|-------|
| Docs | Quickstart works verbatim; examples current; search finds answers |
| API/SDK | Consistent naming; sensible defaults; idempotency; pagination |
| Errors | Say what happened, why, and how to fix; include request IDs |
| CLI | `--help` useful; predictable flags; machine-readable output |
| Versioning | Changelog, deprecation notices, migration guides |

### 5. Score and prioritize

Score each step; fix the largest contributors to time-to-first-success first.

### 6. Re-run after fixes

Track time-to-first-success as the headline metric.

## Rules

- Walk it as a newcomer, in a clean environment.
- Time every step.
- Every error message must say how to fix it.
- Docs examples must run verbatim.
- Measure time-to-first-success before and after.

## Examples

**Internal deployment platform:** Fresh walkthrough took 3h40m to first deploy: undocumented VPN step, token scope error with no hint, stale YAML example. Fixes: preflight check command, actionable error text, tested examples in CI. Second walkthrough: 25 minutes.

## Common Mistakes

- **Auditing as an expert** with configured machines.
- **Reviewing docs without running them.**
- **Error messages without remedies.**
- **Ignoring the upgrade path.**
- **No baseline time.**

## When NOT to Use

- End-user (non-developer) product usability — use `run-heuristic-evaluation`.
- Designing a new API's resource model — use `design-api`.
- Internal engineering productivity programs broadly — use `design-platform-engineering-model`.
