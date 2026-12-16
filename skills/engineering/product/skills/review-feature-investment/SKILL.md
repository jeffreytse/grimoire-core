---
name: review-feature-investment
description: Use when deciding whether a specific feature deserves engineering investment — a sales-requested capability, a "table stakes" enterprise feature, a retention fix, or a strategic bet — and the debate is running on loudness, anecdotes, or a single big deal rather than on revenue connection, full cost, and strategic value.
source: Marty Cagan, "Inspired", 2nd ed. 2017 (value and business-viability risks); Donald Reinertsen, "The Principles of Product Development Flow", 2009 (cost of delay); Madhavan Ramanujam & Georg Tacke, "Monetizing Innovation", 2016; Dean Leffingwell, "SAFe" WSJF; deanpeters/Product-Manager-Skills feature-investment-advisor (CC BY-NC-SA 4.0)
tags: [feature-prioritization, roi, business-case, cost-of-delay, product-manager, investment-decision]
related: [calculate-customer-lifetime-value, calculate-cac-ltv, apply-opportunity-cost-analysis, calculate-decision-expected-value, apply-kano-model, design-experiment]
---

# Review a Feature Investment

Decide build, test-first, defer, or decline by tracing how the feature makes or saves money, costing it over its full life, comparing return to the next-best use of the team, and only then weighing strategic value.

## Why This Is Best Practice

**Adopted by:** Business-viability assessment is one of the four product risks in Cagan's *Inspired*, the reference text for product management at technology companies; cost-of-delay and WSJF (Reinertsen, SAFe) are used to sequence investments in large agile organizations; Ramanujam & Tacke (Simon-Kucher) argue monetization must be designed before a feature is built.
**Impact:** Making the revenue mechanism explicit exposes features justified by one prospect or by vague "strategic" value, and counting ongoing cost (infrastructure, support, maintenance) prevents features that are profitable to sell but unprofitable to run.
**Why best:** Gut-feel and HiPPO prioritization overweight the loudest request; pure scoring models (RICE) hide the money logic. A revenue-connection → cost → return → strategy sequence keeps strategic overrides honest by making them explicit.

Sources: Cagan, *Inspired* (2017); Reinertsen (2009); Ramanujam & Tacke (2016)

## Steps

### 1. Describe the feature and the claim

One sentence on the feature, who asked, and the claimed benefit. Note who is pushing and why.

### 2. Identify the revenue connection

| Connection | Model it as |
|------------|-------------|
| Direct monetization (tier, add-on, usage) | Expected buyers × price × gross margin |
| Conversion | Lift in trial-to-paid or win rate × pipeline × deal value |
| Retention | Churn reduction in affected segment × revenue × remaining lifetime |
| Expansion | Upgrade or seat growth it enables |
| None directly | Go to strategic value; label it honestly |

Use ranges (low / expected / high), not single numbers. Evidence for the lift: lost-deal reasons, churn reasons, usage data, customer interviews — not one prospect's promise.

### 3. Cost it over its life

- One-time build: people × time (include design, QA, docs).
- Ongoing COGS: infrastructure, third-party fees, processing.
- Ongoing OpEx: support load, maintenance, security and compliance upkeep.
- Opportunity cost: what the same team would otherwise ship.

### 4. Compute return and payback

Return = (incremental gross profit over a stated horizon − lifetime cost) ÷ cost. Payback = months until cumulative gross profit covers build cost. Use gross margin, not revenue. Run the low case: does it still work?

### 5. Compare against cost of delay

Estimate value lost per month of waiting (deals stalled, churn continuing). High cost of delay with small size argues for doing it now; low cost of delay argues for deferring regardless of total value (WSJF logic).

### 6. Weigh strategic value explicitly

Score only real strategic reasons: competitive moat, platform enabler for named future work, market-entry requirement (e.g. enterprise security/compliance), risk reduction. Each must name what it unlocks and when. "Strategic" without a named consequence counts as zero.

### 7. Decide

| Verdict | When |
|---------|------|
| Build | Positive return in the expected case, or a named strategic reason that outweighs a weak return |
| Test first | Return hinges on one uncertain assumption — run a cheap test (fake door, pilot, pre-sale) |
| Defer | Positive but lower than the alternative use of the team, or low cost of delay |
| Decline | Negative in the expected case and no named strategic value |

Write the verdict, the assumption it most depends on, and the signal that would change it.

## Rules

- Name the revenue mechanism before estimating anything.
- Use gross margin and lifetime cost, not revenue and build cost.
- Ranges, not point estimates; always check the low case.
- Strategic value must name what it unlocks.
- Compare against the next-best use of the same team.

## Examples

**SSO/SAML for enterprise plan:** Connection = conversion; lost-deal log shows 9 of the last 20 enterprise losses cited SSO. Cost = two engineer-months plus ongoing support. Expected case payback under two quarters; strategic reason (enterprise entry requirement) reinforces. Verdict: build.

**Custom export format for one prospect:** Connection = one deal, no other requests; ongoing maintenance for a bespoke format. Expected return negative outside that deal. Verdict: decline; offer API access instead.

## Common Mistakes

- **One big prospect as the business case.**
- **Revenue instead of margin** — usage-heavy features can lose money per customer.
- **Ignoring run cost** — support and maintenance outlive the build.
- **"Strategic" as a trump card** with no named consequence.
- **Point estimates** that hide the downside.

## When NOT to Use

- Ranking a whole backlog — use a prioritization framework.
- Evaluating a pricing change — use `review-pricing-change`.
- Testing whether a change moves a metric — use `design-experiment`.
