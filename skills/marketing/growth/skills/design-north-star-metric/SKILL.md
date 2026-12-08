---
name: design-north-star-metric
description: Use when product, growth, and operations teams chase different numbers — signups, page views, revenue, campaign clicks — and pull in different directions, and the organization needs one metric that captures the value users get and connects strategy to the input metrics each team can move.
source: Amplitude, "The North Star Playbook" (John Cutler & Sean Ellis, 2019); Sean Ellis & Morgan Brown, "Hacking Growth" (2017)
tags: [north-star-metric, product-metrics, input-metrics, growth-strategy, metric-tree, alignment]
related: [design-strategy-kernel, write-okrs, design-kpi-dashboard, design-growth-loop, design-customer-lifecycle-segmentation, apply-goodharts-law]
---

# Design North Star Metric

Pick one metric that measures the core value customers get and predicts long-term business results, break it into 3–5 input metrics teams can influence, and use that tree to connect goals, strategy and daily work.

## Why This Is Best Practice

**Adopted by:** The North Star Framework, documented in Amplitude's North Star Playbook and Ellis & Brown's "Hacking Growth," is widely used by product-led companies. Commonly cited examples include Airbnb (nights booked), Spotify (time spent listening), Facebook's early focus on daily active users, and Slack (messages sent within teams). Product analytics vendors (Amplitude, Mixpanel) and growth programs (Reforge) teach it as the standard way to align product and growth work.
**Impact:** A single value metric with defined inputs gives every team a shared answer to "does this work matter?" and reduces optimization of vanity metrics. Because a good north star measures delivered value, it tends to lead revenue — improvements show up in retention and revenue later — so teams get an earlier signal than revenue alone.
**Why best:** The alternatives — many uncoordinated team KPIs, or revenue as the only goal — lead teams to optimize local numbers (signups that never activate, clicks that never convert) or to extract value without creating it. A north star plus input tree keeps focus on customer value while showing each team its lever.

Sources: Amplitude, "The North Star Playbook" (2019); Ellis & Brown, "Hacking Growth: How Today's Fastest-Growing Companies Drive Breakout Success" (2017)

## Steps

### 1. Name the core value moment

What does the customer get that makes them come back? (A ride completed, a lesson finished, a document collaborated on, a night stayed.)

### 2. Draft candidate metrics and test them

| Test | Question |
|------|----------|
| Expresses value | Does it rise only when customers get real value? |
| Leads revenue | Does it predict retention and revenue over time? |
| Measurable | Can we compute it reliably and often (weekly)? |
| Actionable | Can teams influence it through their work? |
| Understandable | Can everyone explain it in one sentence? |

Reject vanity metrics (registered users, page views, downloads) that can grow without value delivered. Write the final metric precisely, including the time window: "Weekly active teams that send ≥ 20 messages."

### 3. Break it into input metrics

Identify 3–5 inputs that combine to drive the north star, usually along breadth (how many users), depth (how much they engage), frequency (how often) and efficiency (how quickly they reach value). Example: weekly active teams = new teams activated + existing teams retained; messages per team = members invited × messages per member.

### 4. Assign inputs to teams

Each team owns one or more input metrics and sets its goals (`write-okrs`) on them. Check that every major team's work maps to an input.

### 5. Add guardrails

Pair the north star with counter-metrics that catch gaming or harm (`apply-goodharts-law`): e.g., revenue per user, support tickets, unsubscribes, content quality.

### 6. Review and revisit

Review the north star and inputs weekly or monthly. Revisit the choice when the business model or strategy changes (`design-strategy-kernel`); a north star typically lasts years, not quarters.

## Rules

- The north star measures value delivered to customers, not activity or vanity.
- It must lead long-term revenue and retention.
- Define it precisely, with a time window.
- Break it into 3–5 input metrics teams can move.
- Every team's goals map to an input.
- Pair it with guardrail metrics.

## Examples

**Online language-learning app:** Candidates: downloads (vanity), daily active users (activity), lessons completed per week by learners (value). Chosen: weekly learners completing ≥ 3 lessons. Inputs: new learners reaching first lesson (onboarding team), week-2 retention (lifecycle team), lessons per learner (content team), streak recovery (engagement team). Guardrail: lesson quality ratings.

## Common Mistakes

- **Revenue as the north star:** a result, not the value that drives it.
- **Vanity metrics:** signups and downloads that rise without engagement.
- **Too many "north stars":** five metrics means no north star.
- **No inputs:** teams can't see how their work moves the number.
- **No guardrails:** teams game the metric (e.g., spammy notifications to boost sessions).

## When NOT to Use

- Very early products still searching for product-market fit — focus on qualitative learning and retention signals first.
- Businesses whose value is delivered in rare, one-off transactions — use outcome measures per transaction instead.
- Setting quarterly team objectives in detail — use `write-okrs` once the north star exists.
