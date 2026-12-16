---
name: calculate-saas-retention-metrics
description: Use when a subscription business reports headline ARR growth but nobody knows whether existing customers are expanding or leaking, when gross and net retention are quoted inconsistently, or when a board, investor, or planning review asks for NRR, GRR, churn, or cohort retention.
source: David Skok, "SaaS Metrics 2.0 – A Guide to Measuring and Improving What Matters", forEntrepreneurs (2013); Mamoon Hamid, "SaaS Quick Ratio" (Social Capital, 2015); KeyBanc Capital Markets & Sapphire Ventures, annual Private SaaS Company Survey; Bessemer Venture Partners, "State of the Cloud" reports; deanpeters/Product-Manager-Skills saas-revenue-growth-metrics + finance-metrics-quickref (CC BY-NC-SA 4.0)
tags: [saas-metrics, net-revenue-retention, churn, cohort-analysis, product-manager, revenue-quality, subscription]
related: [calculate-saas-capital-efficiency, calculate-cac-ltv, calculate-startup-unit-economics, diagnose-customer-churn, design-kpi-dashboard]
---

# Calculate SaaS Retention Metrics

Decompose recurring revenue into new, expansion, contraction, and churn, then compute gross and net revenue retention, logo churn, quick ratio, and cohort curves so growth quality is visible rather than hidden in a blended total.

## Why This Is Best Practice

**Adopted by:** The standard reporting set in SaaS board decks and investor diligence; defined in David Skok's SaaS Metrics 2.0, benchmarked annually by KeyBanc/Sapphire and Bessemer, and disclosed (as NRR / dollar-based net retention) in the filings of public SaaS companies such as Snowflake, Datadog, and Twilio.
**Impact:** Headline growth can rise while the installed base leaks; GRR and NRR separate "we sell well" from "customers stay and grow", and cohort curves show whether newer customers retain better or worse than older ones — the earliest signal of product–market fit drift.
**Why best:** A single churn percentage conflates logos with dollars and blends segments; the MRR bridge plus GRR/NRR plus cohorts is the minimal set that tells you where revenue comes from and where it goes.

Sources: Skok, SaaS Metrics 2.0 (2013); Hamid, SaaS Quick Ratio (2015); KeyBanc/Sapphire Private SaaS Survey; Bessemer, *State of the Cloud*

## Steps

### 1. Build the MRR (or ARR) bridge

For each period: `Ending MRR = Starting MRR + New + Expansion − Contraction − Churned`. Exclude one-time fees and services. Reconcile the bridge to finance's recurring revenue before computing anything else.

### 2. Compute retention on the starting base

Use only customers who existed at the start of the period (usually trailing 12 months):

- **Gross revenue retention (GRR)** = (Starting ARR − Contraction − Churn) ÷ Starting ARR. Capped at 100%; measures leakage alone.
- **Net revenue retention (NRR)** = (Starting ARR + Expansion − Contraction − Churn) ÷ Starting ARR. Measures whether the base grows on its own.
- **Logo churn** = customers lost ÷ customers at start. Report separately from revenue churn.

Never include new-customer revenue in the numerator.

### 3. Compute the quick ratio

`Quick ratio = (New MRR + Expansion MRR) ÷ (Churned MRR + Contraction MRR)`. Hamid's heuristic treats ~4 as efficient growth; below ~1 the business is shrinking. Use it as a trend indicator, not a target.

### 4. Convert periods correctly

Monthly and annual churn do not convert by multiplying by 12: annual retention = (1 − monthly churn)^12. State the period on every number.

### 5. Build cohort curves

Group customers by start month or quarter; plot revenue (and logo) retention by months since start. Check whether curves flatten (a retained core exists) and whether recent cohorts sit above or below older ones.

### 6. Segment before concluding

Split GRR/NRR and cohorts by segment (SMB vs. enterprise), plan, channel, and region. Blended NRR often hides a strong enterprise base subsidizing a leaking SMB base.

### 7. Interpret against context, not a single benchmark

Compare to your own trend first, then to segment-appropriate published benchmarks (KeyBanc/Sapphire, Bessemer). Enterprise-focused companies typically show higher NRR than SMB-focused ones; say which peer set you compared to.

## Rules

- State the period, basis (ARR vs. MRR), and segment for every metric.
- GRR never exceeds 100%; if yours does, the formula includes expansion or new revenue.
- Report logo churn and revenue churn separately.
- Use cohorts or segments before drawing conclusions from blended figures.
- Treat published benchmarks as context with a named source, not pass/fail thresholds.

## Examples

**Masked leak:** A company at $4M ARR growing fast reports NRR of 103%. The bridge shows GRR of 82%: expansion from a few large accounts offsets heavy SMB churn. The team splits reporting by segment and opens a churn diagnosis for SMB instead of celebrating NRR.

**Cohort signal:** Cohort curves for the last three quarters sit below earlier cohorts at month 6, coinciding with a shift to a cheaper paid channel. Retention, not acquisition volume, becomes the channel evaluation criterion.

## Common Mistakes

- **New revenue in NRR** — inflates retention and hides churn.
- **Monthly churn × 12** — overstates annual churn compared with the compounding formula.
- **One blended number** — segment economics disappear.
- **Including services and one-time fees** in recurring revenue.
- **Benchmark worship** — comparing an SMB product to enterprise NRR medians.

## When NOT to Use

- Acquisition efficiency and burn — use `calculate-saas-capital-efficiency`.
- Per-customer profitability (CAC, LTV, payback) — use `calculate-cac-ltv` or `calculate-startup-unit-economics`.
- Finding why customers leave — use `diagnose-customer-churn`.
- Non-recurring, transactional businesses — use repeat-purchase and lifecycle metrics instead.
