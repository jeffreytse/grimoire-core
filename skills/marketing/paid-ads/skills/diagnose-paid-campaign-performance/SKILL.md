---
name: diagnose-paid-campaign-performance
description: Use when paid advertising underperforms — cost per lead or acquisition rose, ROAS fell, a campaign that worked stopped working, leads are cheap but never close, or the team wants to kill, keep, or scale a campaign — and the cause could lie in tracking, offer, audience, creative, landing page, or sales follow-up rather than in the ad settings.
source: Google Ads Help (performance diagnostics, auction insights, learning periods, conversion delay); Meta Business Help Center (learning phase, ad relevance diagnostics, frequency); Les Binet & Peter Field, "The Long and the Short of It" (IPA, 2013); Byron Sharp, "How Brands Grow" (2010); Eliyahu Goldratt, "The Goal" (1984) — find the constraint; coreyhaines31/marketingskills ads (MIT); realkimbarrett/advertising-skills performance-diagnosis (MIT)
tags: [paid-ads, campaign-diagnosis, cpa, roas, funnel-bottleneck, ad-performance]
related: [audit-ad-conversion-tracking, calculate-roas-target, design-ad-creative-testing, audit-marketing-funnel, design-offer-value-stack]
---

# Diagnose Paid Campaign Performance

Find the single constraint behind poor paid performance by checking, in order, measurement, the funnel stage where the metric broke, and then offer, audience, creative, landing page, and sales follow-up — separating facts from hypotheses before changing anything.

## Why This Is Best Practice

**Adopted by:** Ad platforms provide diagnostics (auction insights, relevance diagnostics, learning-phase status) precisely because surface metrics like CPA hide multiple causes. The theory of constraints (Goldratt) teaches fixing the one bottleneck rather than tuning everything; marketing effectiveness research (Binet & Field; Sharp) cautions against judging campaigns only on short-term, last-click metrics.
**Impact:** Most "the ads stopped working" problems are tracking breaks, auction changes, creative fatigue, or post-click issues. Changing bids and budgets blindly resets learning and can make results worse.
**Why best:** A fixed diagnostic order — measurement first, then the metric tree — avoids the common trap of guessing and changing several things at once.

Sources: Google Ads Help; Meta Business Help Center; Binet & Field (IPA, 2013); Sharp, *How Brands Grow* (2010); Goldratt, *The Goal* (1984); coreyhaines31/marketingskills ads (MIT); realkimbarrett/advertising-skills performance-diagnosis (MIT)

## Steps

### 1. State the symptom precisely

Which metric, which campaigns, since when, compared with what baseline? Exclude the most recent days where conversions are still posting. Note any changes made around the start date (bids, budgets, creative, site, tracking, pricing, seasonality).

### 2. Rule out measurement first

Did conversion volume drop to zero or change abruptly? Did platform and backend numbers diverge suddenly? If so, check tracking before anything else (see `audit-ad-conversion-tracking`).

### 3. Decompose the metric

CPA = CPM ÷ (1000 × CTR × CVR) (cost per click divided by conversion rate). Walk the tree: did cost per impression rise (auction, audience size, seasonality), click-through fall (creative fatigue, relevance), or post-click conversion fall (landing page, offer, form, site speed)? For lead-gen, extend to lead-to-qualified and qualified-to-closed rates.

### 4. Check each layer against its evidence

- **Offer** — did price, promotion, or competitor offers change? Is the offer weak for cold traffic?
- **Audience** — saturation, rising frequency, too-narrow targeting, broadened automation drifting off-target, missing exclusions (existing customers).
- **Creative** — falling CTR with rising frequency signals fatigue; mismatch between ad promise and page.
- **Landing page** — load time, broken forms, message mismatch, mobile issues.
- **Sales** — slow follow-up or poor qualification making good leads look bad.
- **Platform state** — learning phase reset after edits, limited budget, bid strategy constraints.

### 5. Write facts, hypotheses, and missing data

Separate what you observed from what you suspect, and label inputs you do not have as missing rather than estimating them. Rank hypotheses by evidence and size of impact.

### 6. Test the top hypothesis with one change

Make one change aimed at the constraint, let it run long enough to exit learning and gather conversions, and compare against the baseline or a holdout.

### 7. Decide kill, keep, or scale

Use the target set from unit economics (see `calculate-roas-target`), the campaign's role in the funnel (prospecting vs retargeting), and evidence of incrementality — not last-click CPA alone.

## Rules

- Measurement is checked before media changes.
- Decompose the metric before naming a cause.
- One change at a time; respect learning periods.
- Facts, hypotheses, and missing data are reported separately.
- Judge campaigns on their role and incrementality, not only last-click results.

## Examples

**CPA doubled overnight:** Decomposition showed CTR and CPM unchanged but conversions halved — a site release had broken the form's thank-you event. Fixing tracking restored reported CPA; no media changes were needed.

**Gradual decline over six weeks:** Frequency had climbed and CTR fell steadily on the same three ads. New angles (see `write-ad-angle-variations`) restored CTR; bids were left alone.

## Common Mistakes

- **Changing bids and budgets first.**
- **Editing several things at once**, resetting learning and hiding the cause.
- **Reading incomplete recent data.**
- **Blaming ads for sales follow-up problems.**
- **Killing prospecting** because last-click CPA looks worse than retargeting.

## When NOT to Use

- Building new campaigns from scratch — use `design-ppc-campaign`.
- Tracking is the known problem — use `audit-ad-conversion-tracking`.
- Planning structured creative tests — use `design-ad-creative-testing`.
