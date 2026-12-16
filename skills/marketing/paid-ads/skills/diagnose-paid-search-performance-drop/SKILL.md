---
name: diagnose-paid-search-performance-drop
description: Use when a paid search or shopping account suddenly delivers fewer conversions, less conversion value, fewer leads, or lower impression share than the prior period, and you need to find whether tracking, traffic, auction competitiveness, budget, or conversion rate caused it before changing bids or budgets.
source: Google Ads Help — "About impression share", "Search lost IS (rank)" and "Search lost IS (budget)", "Change history", "Diagnose conversion tracking", "About conversion delays"; Microsoft Advertising Help — impression share and conversion tracking docs; Brad Geddes, "Advanced Google AdWords" (3rd ed., 2014); google/skills google-ads-api-account-diagnostics (Apache-2.0)
tags: [paid-search, ppc, google-ads, impression-share, conversion-tracking, performance-diagnosis]
related: [design-ppc-campaign, calculate-roas-target, design-offline-conversion-import, diagnose-ecommerce-sales-decline, audit-marketing-funnel]
---

# Diagnose Paid Search Performance Drop

Decompose the drop into a funnel — measurement, impressions, clicks, conversion rate, value — compare equal periods, and test the cheap explanations (tracking breaks, recent changes, reporting lag) before blaming the auction.

## Why This Is Best Practice

**Adopted by:** The diagnostic tools Google Ads and Microsoft Advertising provide — impression share split into rank- and budget-lost, change history, conversion tracking diagnostics, segment-level reporting — are built around this decomposition, and it is the standard approach taught in paid-search practice.
**Impact:** Many apparent conversion collapses are measurement problems (a broken tag, a failed offline upload, conversion lag on recent days) or self-inflicted changes; acting on them with bid or budget changes compounds the damage.
**Why best:** Jumping straight to bid changes treats every drop as an auction problem. The funnel isolates which stage moved, so the fix targets the real cause.

Sources: Google Ads Help (impression share, change history, conversion diagnostics, conversion delay); Microsoft Advertising Help; Geddes, *Advanced Google AdWords* (2014)

## Steps

### 1. Frame the comparison

Pick equal-length periods (and the same weekdays); also compare year-over-year for seasonality. Exclude the most recent days if conversions are attributed to click date and the typical conversion lag hasn't elapsed.

### 2. Rule out measurement first

- Did conversions drop while clicks didn't? Check tag/conversion-action status, site releases, consent banner changes, and the conversion-action breakdown — one action going to zero is a tracking break.
- If you import offline conversions, check upload job health and match/success counts.
- Check whether conversion action settings (counting, attribution model, primary/secondary) changed.

### 3. Check change history

List account changes in and just before the drop window: budgets, bid strategies or targets, keywords paused, negative keywords, ads disapproved, audiences, locations, schedules. Smart bidding changes trigger learning periods.

### 4. Decompose the funnel

Conversions = impressions × CTR × conversion rate. Value = conversions × average value. Find which factor moved, then segment it by campaign, device, network, geography, and match type/search term.

### 5. Diagnose impression loss

| Signal | Meaning | Typical action |
|--------|---------|----------------|
| Search lost IS (budget) high | Campaign runs out of budget | Raise budget or reallocate from low-ROAS campaigns |
| Search lost IS (rank) high | Ad rank too low — bid, quality, or ad assets | Improve relevance/landing page/assets, or adjust targets |
| Impressions down, IS stable | Search demand fell | Check search-volume trends; seasonality |
| New competitor in auction insights | Competitive pressure | Re-evaluate targets against margin |

### 6. Diagnose conversion-rate loss

Segment by landing page and device; check site speed, outages, form or checkout changes, stock/pricing changes, and promotions ending. Coordinate with web analytics (`diagnose-ecommerce-sales-decline`).

### 7. Conclude with evidence and a single change

Write the cause with the supporting segment data, make the smallest targeted fix, and set a date to re-check. Avoid stacking several changes that make the outcome unreadable.

## Rules

- Compare equal, seasonally comparable periods; respect conversion lag.
- Measurement and change history are checked before the auction.
- Decompose into impressions, CTR, conversion rate, and value.
- Budget-lost and rank-lost impression share mean different fixes.
- One targeted change at a time, with a follow-up date.

## Examples

**Leads down 40% this week:** Clicks flat, conversion rate collapsed on mobile only. Conversion-action breakdown showed the "form submit" action at zero since a site release that changed the thank-you URL. Tag fixed; no bid changes made. Reported leads recovered the next day.

**Revenue down, conversions flat:** Average conversion value fell; segmenting by campaign showed shopping impressions down with rank-lost IS rising after the tROAS target was raised. Reverted the target in steps; impression share and value recovered over two weeks.

## Common Mistakes

- **Reading the last 3 days** before delayed conversions arrive.
- **Raising bids on a tracking outage.**
- **Raising budget when the loss is rank-based** (or vice versa).
- **Ignoring change history** — the cause is often an internal edit.
- **Making several changes at once.**

## When NOT to Use

- Building campaigns from scratch — use `design-ppc-campaign`.
- Setting profitability targets — use `calculate-roas-target`.
- Whole-funnel ecommerce declines not tied to paid search — use `diagnose-ecommerce-sales-decline`.
