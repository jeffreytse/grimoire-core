---
name: apply-heart-framework
description: Use when a product team needs to measure user experience — a redesign is shipping and nobody agreed how success will be judged, dashboards track page views and clicks that don't reflect whether users are better off, or design work can't show its effect in numbers.
source: Kerry Rodden, Hilary Hutchinson and Xin Fu, "Measuring the User Experience on a Large Scale — User-Centered Metrics for Web Applications" (CHI 2010, Google); Jeff Sauro and James R. Lewis, "Quantifying the User Experience" (2nd ed., 2016); Charles Goodhart / Marilyn Strathern on metric gaming; owl-listener/designer-skills metrics-definition (MIT)
tags: [ux-metrics, heart-framework, goals-signals-metrics, product-analytics, success-criteria, measurement]
related: [design-north-star-metric, design-event-tracking-plan, design-launch-success-metrics, run-product-analytics-investigation, design-experiment, apply-goodharts-law]
---

# Apply HEART Framework

Pick the HEART categories (Happiness, Engagement, Adoption, Retention, Task success) that matter for this product or feature, and for each write Goals → Signals → Metrics so every number you track traces to a user outcome.

## Why This Is Best Practice

**Adopted by:** Developed at Google by Rodden, Hutchinson and Fu and used across Google products; it is a widely taught UX measurement framework in industry and in UX research curricula.
**Impact:** Without a framework, teams track what's easy to log (page views, clicks) and miss whether users accomplish their goals. HEART separates attitude (Happiness), behavior (Engagement, Adoption, Retention), and effectiveness (Task success), so a "win" on one can be checked against the others.
**Why best:** The Goals-Signals-Metrics process forces the team to agree on what success means before choosing numbers, which prevents vanity metrics and makes design decisions testable.

Sources: Rodden, Hutchinson & Fu (CHI 2010); Sauro & Lewis (2016)

## Steps

### 1. Pick the scope

Whole product, one feature, or one flow. HEART works at each level, but metrics differ.

### 2. Select relevant categories

Not every category applies. An internal admin tool may care about Task success and Happiness but not Engagement; a new feature cares about Adoption first.

- **Happiness** — attitude: satisfaction, perceived ease (surveys such as SUS, SEQ, CSAT).
- **Engagement** — depth/frequency of use among active users.
- **Adoption** — new users of the product or feature in a period.
- **Retention** — users who return or keep using over time.
- **Task success** — effectiveness and efficiency: completion rate, time on task, error rate.

### 3. Write goals in user terms

"New team admins can invite their whole team in their first session." Not "increase invites."

### 4. Identify signals

What user action or attitude would indicate progress toward the goal? "Admin sends invites to 3+ people on day one." Check the signal can be logged or surveyed, and is sensitive to the design change.

### 5. Define metrics

Turn signals into precise, comparable numbers with a denominator and time window: "% of new admins who invite ≥3 teammates within 24h of signup, weekly cohort." Prefer rates and ratios over raw counts.

### 6. Add guardrails

For each metric, name what could get worse if it is gamed (e.g. invites up but spam complaints up). Goodhart's law applies: once a measure becomes a target, it can stop measuring what you wanted.

### 7. Baseline, instrument, and review

Record current values before launch, instrument via the event plan, and review on a fixed cadence, pairing numbers with qualitative research to explain movement.

## Rules

- Goals before signals before metrics.
- Only include categories that serve the goal.
- Every metric has a denominator, time window, and segment.
- Pair behavioral metrics with at least one attitudinal or task-success measure.
- Every target metric has a guardrail.

## Examples

**Feature launch:** Shared folders. Adoption: % of weekly active users who create a shared folder. Task success: completion rate for "share with a colleague" in usability tests. Happiness: post-share SEQ. Retention: % of creators who add files a week later. Engagement deliberately excluded — more time in folders isn't the goal.

**Vanity metric replaced:** "Time on site" for a help center was rising — because users couldn't find answers. HEART reframed it as Task success: % of help sessions with no follow-up support ticket within 48h.

## Common Mistakes

- **Using all five categories by default**, diluting focus.
- **Raw counts** that grow with traffic and hide rate changes.
- **Engagement as success** for tasks users want to finish quickly.
- **No baseline**, so post-launch numbers can't be interpreted.
- **Metrics without guardrails**, inviting gaming.

## When NOT to Use

- Defining one company-wide metric — use `design-north-star-metric`.
- Deciding causally whether a change worked — use `design-experiment`.
- Writing the event schema — use `design-event-tracking-plan`.
