---
name: plan-production-launch
description: Use when preparing to launch a new service, feature, or major change to production users — and readiness is judged by "the code is merged," with no checklist for monitoring, rollback, capacity, security, or who is on call when it goes live.
source: Betsy Beyer et al., "Site Reliability Engineering" (Google/O'Reilly, 2016), ch. 27 "Reliable Product Launches at Scale" — Launch Coordination Checklist; Google SRE "production readiness review" practice; DORA, "Accelerate State of DevOps" reports; Addy Osmani agent-skills (shipping-and-launch), MIT
tags: [production-launch, launch-checklist, production-readiness, rollback-plan, staged-rollout, monitoring]
related: [design-deployment-strategy, apply-feature-toggles, plan-incident-response, run-load-test, design-slo, write-release-note]
---

# Plan Production Launch

Run a launch checklist before going live — monitoring, rollback, capacity, security, dependencies, communication and on-call — then roll out in stages and watch defined signals.

## Why This Is Best Practice

**Adopted by:** Google's SRE organization uses Launch Coordination Engineering and a launch checklist for every significant launch (SRE book, ch. 27), and production readiness reviews (PRRs) are standard at companies following SRE practices. Staged rollouts with feature flags and canaries are standard at large technology companies, and DORA's research tracks change-failure rate and recovery time as core delivery metrics.
**Impact:** The SRE book reports that Google's launch checklist and coordination process allowed it to run many launches per week while reducing launch-related incidents, by making reliability questions routine rather than ad hoc. DORA's State of DevOps research finds that elite performers combine frequent deployments with low change-failure rates and fast recovery — enabled by small, monitored, reversible releases.
**Why best:** The alternative — launching when code is merged and reacting to problems — discovers missing alerts, capacity limits and absent rollback paths in front of users. A checklist and staged rollout make failures small, visible and reversible.

Sources: Beyer, Jones, Petoff & Murphy, "Site Reliability Engineering" (2016), ch. 27 and Appendix E "Launch Coordination Checklist"; DORA, "Accelerate State of DevOps Report" (annual); addyosmani/agent-skills `shipping-and-launch`

## Steps

### 1. Define the launch

What's launching, to whom, when, the success metrics, and the launch owner. Classify risk (new service vs small feature) to scale the checklist.

### 2. Run the readiness checklist

| Area | Questions |
|------|-----------|
| Monitoring | Dashboards and alerts for errors, latency, saturation and the key business metric? SLOs defined (`design-slo`)? |
| Rollback | Can we revert in minutes? Feature flag kill switch (`apply-feature-toggles`)? Data migrations reversible or backed up? |
| Capacity | Expected load estimated? Load-tested (`run-load-test`)? Autoscaling and quotas set? |
| Dependencies | Downstream services and third parties informed and able to handle load? Failure modes handled? |
| Security & privacy | Security review done? Secrets managed? Data handling compliant? |
| Operations | On-call staffed and briefed? Runbook written? Incident process ready (`plan-incident-response`)? |
| Communication | Support, sales and users informed? Release notes ready (`write-release-note`)? |

### 3. Plan the rollout

Use a staged rollout: internal users → small percentage (canary) → wider percentages → full (`design-deployment-strategy`). Define the signals and thresholds to advance or roll back at each stage.

### 4. Launch and watch

Launch at a time with full team availability (not Friday evening). Watch dashboards actively during each stage; compare against baseline.

### 5. Roll back fast when signals cross thresholds

Don't debug in production under pressure — revert first, investigate after.

### 6. Review after launch

Confirm success metrics, close out issues, and hold a short retrospective; update the checklist with lessons.

## Rules

- No launch without monitoring, alerts and a tested rollback path.
- Scale the checklist to the launch's risk.
- Roll out in stages with predefined advance/rollback thresholds.
- On-call and runbooks ready before launch.
- Roll back first, debug later.
- Feed lessons back into the checklist.

## Examples

**Launching a new recommendation service:** Checklist finds no alert on recommendation latency and no fallback if the service is down. Fixes: latency SLO with alert, fallback to "popular items." Rollout: employees (day 1), 5% (day 2), 25% (day 4), 100% (day 7), with rollback if p95 latency exceeds 300 ms or click-through drops 5%. At 25%, latency spikes from a cache miss storm; the flag is turned off within two minutes, cache warming is added, and the rollout resumes.

## Common Mistakes

- **"Merged = launched":** no operational readiness.
- **Big-bang release:** all users hit by every bug at once.
- **Untested rollback:** discovered broken during the incident.
- **No thresholds:** debate instead of action when metrics dip.
- **Friday evening launches with half the team away.**

## When NOT to Use

- Routine small changes in a mature continuous-delivery pipeline — rely on automated checks and flags.
- Designing deployment mechanics in depth — use `design-deployment-strategy`.
- Handling an incident already in progress — use `plan-incident-response`.
