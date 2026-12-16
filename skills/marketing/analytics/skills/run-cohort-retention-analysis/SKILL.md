---
name: run-cohort-retention-analysis
description: Use when a product's active-user or engagement numbers look healthy in aggregate but nobody knows whether newer users stick as well as older ones — growth may be masking churn, a launch or onboarding change needs evaluating over time, or someone asks whether retention "flattens" — and user activity data must be grouped into cohorts and read as retention curves and a cohort triangle.
source: Andrew Chen, "The Cold Start Problem" (2021) and essays on retention curves; Alistair Croll & Benjamin Yoskovitz, "Lean Analytics" (2013) — cohort analysis; Sean Ellis & Morgan Brown, "Hacking Growth" (2017) — retention phases; Amplitude, "Mastering Retention" playbook; Mixpanel retention report documentation; phuryn/pm-skills cohort-analysis (MIT)
tags: [cohort-analysis, retention-curve, user-engagement, product-analytics, churn-analysis, growth-metrics]
related: [calculate-saas-retention-metrics, diagnose-customer-churn, run-product-analytics-investigation, design-north-star-metric, apply-product-market-fit-test, audit-marketing-funnel]
---

# Run Cohort Retention Analysis

Group users by when (or how) they started, define "retained" by a meaningful value action, build the cohort triangle and retention curves, read them by row, column, and diagonal to separate product changes from calendar effects, and turn the patterns into specific follow-up questions.

## Why This Is Best Practice

**Adopted by:** Cohort retention reports are standard features of product analytics tools (Amplitude, Mixpanel, Google Analytics); *Lean Analytics* and *Hacking Growth* treat cohort analysis as the core method for judging engagement; Andrew Chen popularized the "flattening retention curve" as a signal of product-market fit.
**Impact:** Aggregate actives mix old loyal users with new ones, so fast acquisition can hide that each new cohort retains worse. Cohorts isolate when a change happened and whom it affected.
**Why best:** Single-number retention or DAU/MAU averages blur cohort differences; per-user anecdotes don't generalize. The cohort triangle shows age effects, cohort quality, and calendar events in one view.

Sources: Chen, *The Cold Start Problem* (2021); Croll & Yoskovitz, *Lean Analytics* (2013); Ellis & Brown, *Hacking Growth* (2017); Amplitude and Mixpanel retention documentation

## Steps

### 1. Frame the question

Name the decision: "Did the March onboarding redesign improve early retention?" or "Is retention flattening for any segment?" One question per analysis.

### 2. Define cohort and activity

- **Cohort key:** usually signup week/month; alternatively a behavioral cohort (users who did X in their first week) or acquisition channel.
- **Retained:** performed a *value* action in the period (sent a message, completed an order), not merely logged in.
- **Period:** match natural usage frequency — daily for messaging, weekly for work tools, monthly for purchases.

### 3. Validate the data

Check cohort sizes, missing periods, tracking changes, bots/test accounts, and timezone handling. Flag cohorts too small to read (wide noise) and incomplete recent periods.

### 4. Build the triangle and curves

Rows = cohorts, columns = periods since start, cells = % of cohort retained. Plot each cohort's curve (or grouped cohorts) on the same axes.

### 5. Read in three directions

| Direction | Reveals |
|-----------|---------|
| Row (one cohort over time) | Shape of decay; does it flatten (a retained core) or trend to zero? |
| Column (same age, different cohorts) | Are newer cohorts better or worse at week 1, week 4? Product/onboarding/channel effects |
| Diagonal (same calendar date) | Seasonal events, outages, price changes hitting all cohorts at once |

### 6. Segment before concluding

Cut by channel, plan, platform, geography, or first-week behavior. A blended curve can hide one good and one bad segment; a change in acquisition mix can look like a product change.

### 7. Turn patterns into follow-ups

For each pattern, write the hypothesis and next step: interviews with churned users from the bad cohort, an experiment on onboarding, a check of a channel's quality. Cohort data shows *where and when*, not *why*.

## Rules

- Retention is defined by a value action, at a natural frequency.
- Compare cohorts at the same age, never different ages.
- Mark incomplete periods and small cohorts.
- Segment before attributing a change to the product.
- Report curves and the triangle, not one blended number.

## Examples

**Onboarding change:** Weekly signup cohorts; retained = created at least one project. Week-4 retention for January–February cohorts ~22%; March onward ~29%. Diagonal check shows no calendar event; channel mix unchanged. Evidence supports the redesign; an A/B holdout is suggested to confirm.

**Flattening by segment:** Blended curve decays toward 5% by month 6, but users who invited a teammate in week 1 flatten at ~35%. Follow-up: interview solo users who churned; test prompting invites earlier.

## Common Mistakes

- **Retention = any login**, inflating results with notification opens.
- **Reading the latest cohort's partial period** as a drop.
- **Comparing different ages** ("this month's retention is lower").
- **Ignoring acquisition-mix shifts.**
- **Stopping at charts** without follow-up questions.

## When NOT to Use

- Revenue retention (NRR, GRR, expansion) for subscription finance — use `calculate-saas-retention-metrics`.
- Explaining why a specific churn spike happened — use `diagnose-customer-churn`.
- Too few users per cohort for stable percentages — use qualitative research instead.
