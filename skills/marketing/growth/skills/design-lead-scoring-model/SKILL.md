---
name: design-lead-scoring-model
description: Use when inbound leads, product sign-ups, or target accounts outnumber what sales can work, and the team needs a transparent way to decide who gets contacted first and by whom — or when an existing score is ignored by sales because it does not predict which leads convert.
source: SiriusDecisions (now Forrester) Demand Waterfall (2006, revised 2012 and 2017); HubSpot and Adobe Marketo Engage lead scoring documentation — fit and engagement dimensions; OpenView Partners, product-qualified leads (2018); Aaron Ross & Marylou Tyler, "Predictable Revenue" (2011); firecrawl/skills alexandria product-signup-lead-scoring, inbound-lead-enrichment-and-routing, traffic-intent-account-scoring, icp-account-list-builder (ISC)
tags: [lead-scoring, lead-routing, ideal-customer-profile, product-qualified-leads, sales-marketing-alignment, revops]
related: [apply-account-based-marketing, design-data-enrichment-waterfall, design-go-to-market-strategy, design-kpi-dashboard]
---

# Design Lead Scoring Model

Score leads on two separate axes — fit (do they match the customer profile) and intent (are they showing buying signals now) — using criteria derived from closed deals, route by the combination with the deciding reason attached, and recalibrate against outcomes.

## Why This Is Best Practice

**Adopted by:** The SiriusDecisions Demand Waterfall standardised MQL/SQL stages across B2B marketing; HubSpot and Marketo both separate fit (demographic/firmographic) from engagement (behavioural) scoring; product-led companies add product-qualified leads based on in-product usage.
**Impact:** Sales time goes to leads most likely to close; marketing and sales share one definition of "qualified"; transparent reasons let reps trust and challenge the score.
**Why best:** A single blended points total hides whether a lead is a perfect-fit company doing nothing or a poor-fit student downloading everything; scores built from opinion rather than closed-won data drift until sales ignores them.

Sources: SiriusDecisions/Forrester Demand Waterfall; HubSpot and Marketo documentation; OpenView (2018); Ross & Tyler (2011); firecrawl/skills

## Steps

### 1. Derive the profile from real wins

Pull closed-won and closed-lost deals from the last 12–24 months. Compare industry, headcount band, region, technologies, and buyer role. Keep criteria that clearly separate wins from losses; write them as the ideal customer profile with sales leadership sign-off.

### 2. Define fit criteria

Firmographic: industry, size band, region, tech stack. Person-level: function, seniority, buying role. Include negative criteria (students, competitors, free-mail domains, unsupported regions). Express fit as criteria met out of criteria set, or a tier A/B/C.

### 3. Define intent signals

| Signal type | Examples |
|-------------|----------|
| Engagement | Pricing-page visits, demo request, webinar attendance, reply to outreach |
| Product usage | Activation milestone, team invites, hitting plan limits |
| External triggers | Recent funding, hiring for the team that uses your product, leadership change, traffic growth, new ad activity |

Decay engagement points over time; a visit last week matters more than one last quarter.

### 4. Enrich before scoring

Resolve email to person and company, and fill firmographics (see `design-data-enrichment-waterfall`). Unenriched leads get "insufficient data", not a low score.

### 5. Combine as a matrix, not a sum

| | High intent | Low intent |
|---|---|---|
| **High fit** | Hot — route to sales now | Nurture with targeted outreach / ABM |
| **Low fit** | Self-serve or qualify quickly | Marketing nurture or disqualify |

For product-led motions: product-qualified (fit + usage milestone), sales-assist, or self-serve.

### 6. Route with the reason attached

Apply routing rules (territory, segment, account owner). Each routed lead shows the field that decided it: "Fit A — fintech, 400 staff; intent — Series C last month, hiring 6 data engineers."

### 7. Publish the method

Document each signal, its weight or tier rule, and data sources so reps and marketers can audit it.

### 8. Recalibrate on outcomes

Each quarter, compare conversion rates by score band. If hot leads do not convert meaningfully better than warm ones, the model is not working — adjust criteria and thresholds; retire signals that do not predict.

## Rules

- Fit and intent are separate axes.
- Criteria come from closed-won/lost data, not opinion.
- Negative criteria and decay are part of the model.
- Missing data is "unknown", never "low".
- Every score carries its reason.
- Method is documented and agreed by sales and marketing.
- Recalibrate against conversion every quarter.

## Examples

**Product sign-ups:** 2,000 sign-ups a month. Enrichment resolves 70% to companies. PQL rule: fit A/B plus three teammates invited within 14 days. Output per sign-up: tier (product-qualified, sales-assist, self-serve), reason, and owner. After one quarter, PQLs convert at several times the self-serve rate; the "visited docs" signal showed no lift and was removed.

## Common Mistakes

- **One blended number** — hides fit-versus-intent.
- **Points for every email open** — scores reward activity, not buying.
- **No decay** — last year's webinar keeps a lead hot.
- **Scoring unenriched leads as poor fit.**
- **Never checking whether scores predict conversion.**

## When NOT to Use

- Very low lead volume where sales can work every lead personally.
- Choosing a small set of strategic named accounts — use `apply-account-based-marketing`.
- Filling missing lead data — use `design-data-enrichment-waterfall` first.
