---
name: audit-acquisition-channel
description: Use when deciding whether to scale, keep testing, or kill a specific customer acquisition channel (paid search, paid social, outbound sales, partners, events, content, referrals), when a channel looks cheap on CAC but its customers seem to churn, or when budget must be reallocated across channels.
source: Gabriel Weinberg & Justin Mares, "Traction" (Portfolio, 2015) — Bullseye framework; David Skok, "SaaS Metrics 2.0" (forEntrepreneurs, 2013); Andrew Chen, "The Law of Shitty Clickthroughs" (2012); Brian Balfour, "Four Fits" essays (Reforge, 2017); deanpeters/Product-Manager-Skills acquisition-channel-advisor (CC BY-NC-SA 4.0)
tags: [acquisition-channel, cac, ltv, channel-mix, growth-marketer, budget-allocation, payback-period]
related: [calculate-cac-ltv, calculate-saas-capital-efficiency, design-owned-paid-earned-channel-mix, design-marketing-attribution-model, run-growth-experiment]
---

# Audit an Acquisition Channel

Judge one channel on three axes — unit economics, quality of the customers it brings, and room to scale — and turn the result into a scale, optimize, test, or kill decision.

## Why This Is Best Practice

**Adopted by:** The Bullseye framework (Weinberg & Mares) is a standard startup method for channel selection; channel-level CAC and payback analysis is standard in SaaS finance (Skok) and growth teams; Balfour's channel–model fit is taught widely in Reforge growth programs.
**Impact:** Channels decay as they scale (Chen's law of declining clickthrough) and cheap channels often bring customers who churn; evaluating CAC, retention, and saturation together prevents scaling a channel that looks efficient only on first-touch cost.
**Why best:** CAC-only or volume-only reviews reward the wrong channel; pairing economics with cohort quality and marginal (not average) cost reflects what the next dollar will actually buy.

Sources: Weinberg & Mares, *Traction* (2015); Skok, SaaS Metrics 2.0; Chen (2012); Balfour, "Four Fits" (2017)

## Steps

### 1. Define the channel and the decision

Name the channel precisely (e.g., "LinkedIn paid, mid-market ops managers") and the decision: scale, hold, test further, or kill. Record the stage of the business and the cash constraint — a 24-month payback may be fine with abundant capital and fatal without it.

### 2. Compute channel unit economics

- **Channel CAC** = fully loaded spend (media, tools, people, agency) ÷ customers acquired from the channel.
- **LTV** from the channel's own cohort retention and margin, not the company average.
- **LTV:CAC** and **gross-margin-adjusted payback** months.
- Note attribution method and its bias (last-touch over-credits bottom-funnel channels).

### 3. Assess customer quality

Compare the channel's cohorts to other channels on activation rate, 90-day and 12-month retention, expansion, ACV, and support load. A channel whose customers churn faster has a lower true LTV than the blended number suggests.

### 4. Assess scalability

- **Marginal CAC:** what did the last increment of spend cost per customer versus the average? Rising marginal CAC signals saturation.
- **Headroom:** audience size reached vs. available; frequency caps; inventory limits.
- **Fit:** does the channel match the price point and sales motion (Balfour)? Low-ACV products rarely sustain outbound sales; high-ACV products rarely close through self-serve ads alone.
- **Dependency risk:** single-platform algorithm or policy changes.

### 5. Decide with a matrix

| Economics | Quality | Scalability | Decision |
|-----------|---------|-------------|----------|
| Strong | Strong | Headroom | Scale — raise budget in steps, watch marginal CAC |
| Strong | Weak | Any | Fix targeting or qualification before scaling |
| Weak | Strong | Headroom | Optimize — creative, offer, conversion, sales cycle |
| Weak | Weak | Any | Kill or pause; reallocate budget |
| Unknown | Unknown | — | Run a time-boxed test with pre-set success criteria |

### 6. Set guardrails and a review date

For a scale decision, set the CAC and payback ceiling at which spend stops increasing, and the cohort-retention check at 90 days. For a test, set budget, duration, and pass/fail criteria before starting (`run-growth-experiment`).

## Rules

- Use fully loaded CAC, including people and tools.
- Judge LTV from the channel's own cohorts.
- Decide on marginal, not average, CAC when scaling.
- Pre-register success criteria for channel tests.
- State the attribution model and its bias next to the numbers.

## Examples

**Cheap but leaky:** Paid social shows CAC of $300 against $1,500 for outbound. Cohorts show paid-social customers retain far worse at 12 months, so channel LTV:CAC is lower than outbound's. Decision: tighten targeting to the segment that retains, hold budget flat.

**Saturating winner:** Search delivers 3:1 LTV:CAC on average, but the last budget increase acquired customers at twice the average CAC. Decision: cap search spend at the current level and test a second channel via the Bullseye process.

## Common Mistakes

- **Signups as success** — volume with no activation or retention check.
- **Blended LTV** applied to every channel.
- **Average CAC** used to justify more spend in a saturating channel.
- **Ignoring payback** — a high LTV:CAC with very long payback can still exhaust cash.
- **Killing too early** — judging a sales-led channel before a full sales cycle has elapsed.

## When NOT to Use

- Planning the overall owned/paid/earned mix — use `design-owned-paid-earned-channel-mix`.
- Building the attribution model itself — use `design-marketing-attribution-model`.
- Company-wide efficiency (burn multiple, magic number) — use `calculate-saas-capital-efficiency`.
