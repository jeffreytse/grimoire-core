---
name: write-design-impact-report
description: Use when leadership asks what design actually delivered, when a design team must justify headcount or budget, when a redesign shipped and nobody has connected it to outcomes, or when design reviews keep describing craft ("cleaner, more modern") instead of what changed for users and the business.
source: Kerry Rodden, Hilary Hutchinson & Xin Fu, "Measuring the User Experience on a Large Scale — User-Centered Metrics for Web Applications" (CHI 2010, the HEART framework); McKinsey & Company, "The Business Value of Design" (2018); John Brooke, "SUS — A Quick and Dirty Usability Scale" (1996); Ron Kohavi, Diane Tang & Ya Xu, "Trustworthy Online Controlled Experiments" (2020); owl-listener/designer-skills design-impact-reporting and business-design (MIT)
tags: [design-impact, ux-metrics, stakeholder-reporting, design-leadership, business-case, heart-framework, outcome-measurement]
related: [design-north-star-metric, run-product-analytics-investigation, design-launch-success-metrics, write-executive-summary, design-experiment]
---

# Write Design Impact Report

Report design work as baseline-to-result changes in user, product, and business metrics, with honest attribution and caveats, in the language of the decision the reader has to make.

## Why This Is Best Practice

**Adopted by:** Google's HEART framework was built to tie UX work to large-scale product metrics; McKinsey's design-value study tracked design practices against business performance across hundreds of listed companies; SUS is the most widely used standardized usability questionnaire.
**Impact:** Design teams that report outcomes rather than outputs are funded as an investment; teams that report deliverables ("we shipped 40 screens") are treated as a cost center and cut first.
**Why best:** Craft language persuades other designers only. Metrics with baselines, attribution, and caveats survive scrutiny from finance and product leadership, and the caveats build the credibility the next report depends on.

Sources: Rodden et al., CHI 2010; McKinsey, "The Business Value of Design" (2018); Brooke (1996); Kohavi et al. (2020)

## Steps

### 1. Identify the reader and their decision

Headcount request, quarterly business review, launch retro, portfolio annual summary. The decision sets which metrics lead and how long the report can be.

### 2. Map the work to three metric levels

- **User (leading)** — task success, time on task, error rate, SUS or CSAT, HEART's happiness/engagement/adoption/retention/task-success
- **Product (mid)** — conversion, onboarding completion, feature adoption, support tickets for the flow
- **Business (lagging, shared)** — revenue, churn, cost avoided (support, rework), time-to-market from design-system reuse

Pick 3–5 per initiative. Lead with the level the reader owns.

### 3. State baseline, change, and result

For each metric: value before (with date and sample), the design change in one sentence, value after (with date and sample). Without a baseline there is no impact claim — if none exists, report the baseline you are setting now.

### 4. Attribute honestly

- Controlled experiment → report effect size and confidence interval as measured.
- Before/after only → name concurrent changes (pricing, campaigns, seasonality) and say "contributed to", not "caused".
- Shared outcomes → credit the cross-functional team.

### 5. Translate to business value

Convert where defensible: tickets avoided × cost per ticket; conversion lift × traffic × average order value. Show the arithmetic so finance can check it.

### 6. Write the report

Top: one-paragraph summary with the headline number and the ask. Then a scorecard (initiative | metric | baseline | current | target | status), one before/after case per major initiative, caveats, and next bets. Recurring cadence (quarterly) beats one-off wins — the portfolio of evidence is the argument.

## Rules

- No metric without a baseline, date, and sample.
- Say "contributed to" unless an experiment isolates the effect.
- Report misses and flat results alongside wins.
- Show conversion arithmetic for any money figure.
- Outputs (screens, components) appear only as context, never as the impact.

## Examples

**Onboarding redesign:** Activation (first project created within 7 days) moved from a measured baseline to a higher rate in an A/B test across both arms' full sample; support tickets tagged "setup" fell over the following quarter, also affected by a docs update — reported as contributing factor, with ticket cost arithmetic shown.

**Design system ROI:** Median time to build a standard settings page, measured from tickets before and after component adoption, translated into engineering weeks freed per quarter.

## Common Mistakes

- **Vanity outputs** — "redesigned 12 flows" without any outcome.
- **Claiming sole credit** for shared metrics — destroys trust with product and marketing.
- **Cherry-picking** the one metric that moved.
- **No baseline** captured before launch, making impact unprovable.
- **Over-precise money figures** with hidden assumptions.

## When NOT to Use

- Choosing which metrics a product should track in the first place — use `design-north-star-metric` or `design-launch-success-metrics`.
- Designing the experiment itself — use `design-experiment`.
- Diagnosing why a metric moved — use `run-product-analytics-investigation`.
