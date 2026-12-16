---
name: calculate-saas-capital-efficiency
description: Use when a subscription business must decide whether to accelerate sales and marketing spend, cut burn, or raise capital, when a board asks "is our growth efficient?", or when a business review needs one view of growth, retention, efficiency, and runway instead of disconnected metrics.
source: David Sacks, "The Burn Multiple" (Craft Ventures, 2020); Brad Feld, "The Rule of 40% for a Healthy SaaS Company" (2015); David Skok, "SaaS Metrics 2.0" (forEntrepreneurs, 2013); Scale Venture Partners, SaaS "magic number" writing; KeyBanc Capital Markets & Sapphire Ventures Private SaaS Company Survey; deanpeters/Product-Manager-Skills saas-economics-efficiency-metrics + business-health-diagnostic (CC BY-NC-SA 4.0)
tags: [saas-metrics, burn-multiple, rule-of-40, cac-payback, magic-number, founder, capital-efficiency]
related: [calculate-saas-retention-metrics, calculate-cac-ltv, calculate-startup-unit-economics, audit-acquisition-channel, design-kpi-dashboard]
---

# Calculate SaaS Capital Efficiency

Compute the small set of efficiency ratios — CAC payback, magic number, burn multiple, and Rule of 40 — read them together with retention, and turn the result into a scale, fix, or conserve decision.

## Why This Is Best Practice

**Adopted by:** Venture investors and SaaS boards use these ratios as standard diligence and planning inputs — burn multiple (Craft Ventures), Rule of 40 (widely cited by public-market SaaS investors and in Bessemer and McKinsey SaaS research), CAC payback (Skok, KeyBanc/Sapphire survey), and the magic number for sales-efficiency decisions.
**Impact:** Growth bought with inefficient spend consumes runway without compounding; these ratios show how many dollars of burn or S&M buy a dollar of new recurring revenue, which is what decides whether more spend accelerates the business or just shortens its life.
**Why best:** Each ratio alone is gameable or stage-dependent; read together with GRR/NRR they separate "acquisition engine is efficient" from "retention problem disguised as a sales problem" from "cost structure problem".

Sources: Sacks, "The Burn Multiple" (2020); Feld, "Rule of 40" (2015); Skok, SaaS Metrics 2.0; KeyBanc/Sapphire Private SaaS Company Survey

## Steps

### 1. Collect consistent inputs

For the same period (quarter or trailing 12 months): net new ARR, new + expansion ARR, sales and marketing expense (fully loaded), gross margin %, net burn, revenue growth rate, and profit margin (EBITDA or free-cash-flow margin — state which). Pull GRR and NRR from `calculate-saas-retention-metrics`.

### 2. Compute CAC payback

`CAC payback (months) = S&M spend for new customers ÷ (new MRR × gross margin %)`. Use gross-margin-adjusted revenue; payback on revenue alone understates the time. Compute by segment and channel where possible.

### 3. Compute the magic number

`Magic number = (Quarter's revenue − prior quarter's revenue) × 4 ÷ prior quarter's S&M expense`. A common reading: comfortably above ~0.75 suggests room to invest more in S&M; well below ~0.5 suggests fixing the funnel before adding spend. Treat thresholds as heuristics.

### 4. Compute the burn multiple

`Burn multiple = Net burn ÷ Net new ARR`. Sacks's scale: under 1 is excellent, 1–1.5 great, 1.5–2 good, 2–3 suspect, above 3 bad. Early-stage companies run higher; the trend matters more than a single quarter.

### 5. Compute the Rule of 40

`Revenue growth % + profit margin %`. At or above 40 is the commonly cited bar for a healthy scaled SaaS company. It is a scale-stage test; do not apply it to seed-stage companies.

### 6. Read the set as a diagnosis

| Pattern | Likely problem | Move |
|---------|----------------|------|
| Good payback and magic number, weak GRR | Retention, not acquisition | Fix churn before scaling spend |
| Weak payback, good GRR/NRR | Acquisition cost or channel mix | Re-evaluate channels, pricing, sales motion |
| High burn multiple, good S&M efficiency | Cost structure outside S&M (R&D, G&A) | Review opex and hiring plan |
| All efficient | Under-investing | Accelerate spend in proven channels |

### 7. Check runway and prioritize

`Runway (months) = cash ÷ monthly net burn`. Combine with the diagnosis to rank the top 3 fixes by impact on runway and growth; name an owner and the metric each fix should move.

## Rules

- Use one period and one definition per metric across the whole review; state them.
- Gross-margin-adjust CAC payback.
- Never read one ratio alone — pair efficiency with retention.
- Match benchmarks to stage and segment, and name the benchmark source.
- Separate one-off spend (a big event, a hiring burst) from run-rate before concluding.

## Examples

**Scale or fix:** A Series B company shows CAC payback of 14 months and a magic number of 0.9 but GRR of 80%. The board proposal to double S&M is changed to "fix onboarding and SMB churn first" because acquired revenue is leaking out within a year.

**Hidden cost problem:** Burn multiple of 3.2 with healthy payback and NRR. The diagnosis points to an R&D headcount ramp ahead of revenue; the plan phases hiring against ARR milestones instead of cutting marketing.

## Common Mistakes

- **Payback on revenue, not gross margin** — makes low-margin revenue look efficient.
- **Rule of 40 at seed stage** — penalizes deliberate early investment.
- **Single-quarter verdicts** — seasonality and lumpy deals swing every ratio.
- **Mixing ARR and revenue** in the same ratio without saying so.
- **Benchmarks as targets** — teams optimize the ratio by cutting the spend that drives future growth.

## When NOT to Use

- Retention decomposition and cohorts — use `calculate-saas-retention-metrics`.
- Per-channel decisions — use `audit-acquisition-channel`.
- Non-subscription businesses — use `calculate-startup-unit-economics`.
- Formal valuation or financing terms — consult finance professionals; this is operating analysis.
