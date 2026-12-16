---
name: diagnose-customer-churn
description: Use when churn, cancellations, or renewal rates have worsened and the team is about to launch a retention program, discount, or win-back campaign without knowing why customers leave — or when customers are going quiet and nobody can say whether the cause is onboarding, fit, product value, or something on the customer's side.
source: Nick Mehta, Dan Steinman & Lincoln Murphy, "Customer Success" (Wiley, 2016); Frederick Reichheld, "The Loyalty Effect" (HBR Press, 1996); Clayton Christensen et al., "Competing Against Luck" (2016) — switching forces; Bob Moesta, "Demand-Side Sales 101" (2020); deanpeters/Product-Manager-Skills retention-diagnostic-advisor (CC BY-NC-SA 4.0)
tags: [churn, retention, root-cause-analysis, customer-success, product-manager, renewal-rate, cohort-analysis]
related: [calculate-saas-retention-metrics, design-onboarding-flow, design-customer-success-program, design-customer-lifecycle-segmentation, run-user-interview]
---

# Diagnose Customer Churn

Find the cause behind churn by when it happens, whether customers ever got value, and who is leaving — then match the fix to the cause instead of applying one retention program to every departure.

## Why This Is Best Practice

**Adopted by:** Customer-success practice at subscription companies (Gainsight's methodology in *Customer Success*), lifecycle-based churn analysis in SaaS finance and growth teams, and JTBD switch interviews (Christensen, Moesta) used to learn why customers fire a product.
**Impact:** Reichheld's research established that small improvements in retention have outsized effects on profit; the leverage only materializes when the fix targets the actual cause — a discount saves a price-sensitive customer and does nothing for one who never activated.
**Why best:** Churn is the last event, not the cause. Timing, usage history, and segment together distinguish four causes that need different owners and different fixes; exit-survey reasons alone are known to be shallow and post-rationalized.

Sources: Mehta, Steinman & Murphy, *Customer Success* (2016); Reichheld, *The Loyalty Effect* (1996); Christensen et al., *Competing Against Luck* (2016); Moesta, *Demand-Side Sales 101* (2020)

## Steps

### 1. Define what is churning

Specify logo vs. revenue churn, voluntary vs. involuntary (failed payments), contract vs. month-to-month, and the period the change started. Pull the numbers from `calculate-saas-retention-metrics` by cohort and segment.

### 2. Separate involuntary churn first

Failed cards and expired payment methods are a billing problem with known fixes (retries, card updaters, dunning emails). Remove them before diagnosing product causes.

### 3. Locate churn in the customer lifecycle

Plot time-from-start to churn:

| When they leave | Most likely cause |
|-----------------|-------------------|
| Early (first weeks or months) | Never activated — onboarding or time-to-value |
| At first renewal or trial end | Never a fit, or never activated |
| After a long healthy period | Value faded, or something changed for the customer |
| No pattern | Data cannot separate causes yet — go to step 4 |

### 4. Check usage before departure

For leavers, compare usage history: never used meaningfully (activation), used then declined (value fading — product gaps, competitor, unmet new needs), or used steadily until an event (champion left, merger, budget cut, reorg). This is the cheapest and most decisive check.

### 5. Look for a shared segment

Compare leavers to retainers on size, industry, plan, acquisition channel, and sales rep. A shared trait points to a fit or targeting problem upstream in marketing or sales; no shared trait points to product or service.

### 6. Confirm with switch interviews

Interview 5–10 recent leavers about the timeline of their decision — first thought of leaving, what they tried, what they moved to — rather than asking "why did you leave?". Use `run-user-interview` for technique.

### 7. Match the move to the cause

| Cause | Owner | Move |
|-------|-------|------|
| Never activated | Product / onboarding | Shorten time-to-value (`design-onboarding-flow`) |
| Never a fit | Marketing / sales | Tighten ICP, qualification, and channel targeting |
| Value faded | Product / CS | Health scores, adoption plays, roadmap gaps |
| Something changed | CS / account mgmt | Multi-thread accounts, champion-change alerts |

### 8. Size and verify

Estimate the share of churn each cause explains, start with the largest, and set the metric and cohort that will show whether the fix worked.

## Rules

- Diagnose before prescribing; no retention program without a named cause.
- Report confidence (strong, suggestive, thin) and the one check that would change it.
- Use cohorts and segments, never only the blended churn rate.
- Do not rely on cancellation-form reasons alone.

## Examples

**Early churn:** Churn rose from 6% to 9% and most leavers had under 90 days of tenure with little usage. Diagnosis: never activated, after a signup-flow change removed guided setup. Fix: restore setup, measure 30-day activation by cohort — not a discount campaign.

**Renewal drop:** Service-contract renewals fell sharply on a hardware line with 3-year contracts. Leavers used the product steadily; most had a plant-manager change before renewal. Diagnosis: something changed (champion loss). Fix: multi-contact account plans and renewal outreach 9 months ahead.

## Common Mistakes

- **One program for all churn** — discounts, emails, and calls aimed at every leaver.
- **Trusting exit surveys** — "too expensive" often means "not worth it to us".
- **Ignoring involuntary churn** — losing customers who wanted to stay.
- **Blended rates** hiding a single leaking segment or channel.
- **Fixing the product for customers who were never a fit.**

## When NOT to Use

- Computing churn and retention metrics — use `calculate-saas-retention-metrics`.
- Designing the ongoing customer-success function — use `design-customer-success-program`.
- Lifecycle messaging and win-back campaigns once the cause is known — use `design-customer-lifecycle-segmentation`.
