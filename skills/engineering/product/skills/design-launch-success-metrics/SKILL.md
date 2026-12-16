---
name: design-launch-success-metrics
description: Use when a product or feature is about to launch (or just launched) and nobody has agreed how to tell early whether it is working, what counts as failure, or what the team will do if the numbers come in off track — or when a post-launch dashboard exists but prompts no decisions.
source: Dave McClure, "Startup Metrics for Pirates" (AARRR), 2007; Kaplan & Norton, "The Balanced Scorecard", 1996 (leading and lagging indicators); Croll & Yoskovitz, "Lean Analytics", 2013; Kohavi, Tang & Xu, "Trustworthy Online Controlled Experiments", 2020 (guardrail metrics); deanpeters/Product-Manager-Skills launch-metrics (CC BY-NC-SA 4.0)
tags: [launch-metrics, leading-indicators, guardrail-metrics, decision-triggers, product-manager, post-launch-review]
related: [plan-tiered-product-launch, design-north-star-metric, design-kpi-dashboard, apply-goodharts-law, run-after-action-review]
---

# Design Launch Success Metrics

Before launch, agree a small set of leading and lagging metrics across adoption, commercial, operational, and customer outcomes — each with a sourced baseline, a target, an owner, and pre-agreed response triggers — and schedule the reviews that will act on them.

## Why This Is Best Practice

**Adopted by:** Leading/lagging indicator design is the core of Kaplan & Norton's Balanced Scorecard; AARRR funnel metrics and cohort analysis are standard in growth and product teams (McClure, Lean Analytics); guardrail metrics are standard in experimentation programs at Microsoft, Google, and LinkedIn (Kohavi et al.).
**Impact:** Pre-committed thresholds remove the two classic post-launch failures — rationalizing bad numbers ("it's still early") and overreacting to noise. Leading indicators give a read weeks or months before revenue does.
**Why best:** Vanity dashboards (sign-ups, page views) and revenue-only reviews both arrive too late or measure the wrong thing. A balanced set with guardrails catches "hit the volume target by discounting or shipping defects".

Sources: McClure (2007); Kaplan & Norton (1996); Croll & Yoskovitz (2013); Kohavi, Tang & Xu (2020)

## Steps

### 1. Confirm the launch and its time constants

What launched, to whom, and how long a typical sale or adoption cycle takes. A three-day self-serve trial and a nine-month enterprise sale need different review windows.

### 2. Pick metrics in all four categories

| Category | Question | Leading example | Lagging example |
|----------|----------|-----------------|-----------------|
| Adoption | Are customers buying and using it? | Trials started, setup completed | Active accounts after 90 days, repeat use |
| Commercial | Is it making money as planned? | Pipeline created, deals at list price | Revenue vs plan, win rate, price realization |
| Operational | Can we deliver and support it? | Provisioning on time, first-response time | Tickets per customer, refund/warranty cost |
| Customer | Are they satisfied and willing to say so? | Onboarding satisfaction, early issues | Renewal, reference willingness |

Keep the set small — typically one or two per category. Mark guardrails explicitly (refund rate, early failures, price realization): they don't show success, but breaking one means trouble regardless of volume.

### 3. Separate intake from real demand

Distinguish sell-in (orders, partner stocking, sign-ups) from sell-through (end-customer use, activation). Early intake can be pipeline pulled forward or channel filling, not demand.

### 4. Source every baseline and target

For each metric record the baseline (previous launch, current product, benchmark) and where it came from. The team sets targets; flag any target far above its baseline and ask what will make the difference.

### 5. Agree decision triggers per metric

| Range | Meaning | Response |
|-------|---------|----------|
| Stay the course | Within expected range | No action |
| Adjust | Off track, within team authority | Named owner, named action |
| Escalate | Far off track or guardrail broken | Goes to the forum with decision rights, with options |

State the minimum data points before a trigger fires — with small volumes one deal can swing a metric.

### 6. Name source and owner

Each metric gets one system of record and one named person who reports it. A metric nobody owns is not reviewed.

### 7. Add funnel and cohort views

Map the adapted funnel (acquisition → activation → retention → revenue → referral) to find where launch customers drop. Track cohorts by start month so early adopters don't mask later cohorts.

### 8. Schedule the 30 / 90 / 180-day reviews

At each review, for every metric and every major launch decision: expected, actual, why the gap, what changes. Add a qualitative round (what field teams saw) before the numbers. Feed lifecycle-stance changes forward.

## Rules

- All four categories covered; at least one guardrail.
- Every metric has a baseline source, target, owner, and system of record.
- Triggers and responses agreed before results arrive.
- Leading indicators for the first 30 days; lagging for 90–180.
- Reviews end in decisions, not readouts.

## Examples

**B2B analytics add-on:** Leading — trials started, first dashboard built within 7 days; lagging — paid conversion at 60 days, attach rate; guardrail — support tickets per trial. Trigger: if first-dashboard rate < 40% after 50 trials, onboarding owner runs a fix sprint; if < 20%, escalate to the product council. At day 30 the rate was 31%; the adjust action (template gallery) lifted it before conversion data was due.

**Hardware variant:** Separated distributor orders (sell-in) from installs commissioned (sell-through). At 90 days intake was on plan but commissioning lagged — the channel was stocking, not selling; the team shifted spend to installer training.

## Common Mistakes

- **Only lagging metrics** — revenue tells you in two quarters what activation told you in two weeks.
- **No guardrails** — volume targets met by discounting or shipping defects.
- **Triggers decided after the data** — every miss becomes "still early".
- **Twenty metrics** — nobody can act on all of them.
- **Counting orders as adoption** — sell-in is not sell-through.

## When NOT to Use

- Choosing a single company-wide north-star metric — use `design-north-star-metric`.
- Testing a specific change with a controlled experiment — use `design-experiment`.
- Building an ongoing operational dashboard — use `design-kpi-dashboard`.
