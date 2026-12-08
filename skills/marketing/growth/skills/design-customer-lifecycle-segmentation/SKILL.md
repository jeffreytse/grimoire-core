---
name: design-customer-lifecycle-segmentation
description: Use when every user gets the same messages and offers regardless of how new, active, valuable, or close to leaving they are — and retention, reactivation, or repeat purchase needs a plan per user group instead of one blast to everyone.
source: Arthur M. Hughes, "Strategic Database Marketing" (RFM analysis); Frederick Reichheld, "The Loyalty Effect" (Bain & Company, 1996); Braze and Amplitude lifecycle marketing guides
tags: [customer-lifecycle, rfm-segmentation, retention, churn-prevention, user-operations, reactivation]
related: [design-email-marketing-campaign, calculate-cac-ltv, audit-marketing-funnel, design-user-persona, design-referral-program]
---

# Design Customer Lifecycle Segmentation

Split users by lifecycle stage and by value, then give each segment its own goal, message, channel and success metric.

## Why This Is Best Practice

**Adopted by:** Lifecycle segmentation is the default operating model of CRM and engagement platforms used across consumer tech and retail — Braze, Amplitude, Mixpanel, Salesforce Marketing Cloud and Klaviyo all ship lifecycle stages and RFM segments as built-in features. RFM (recency, frequency, monetary value) has been standard practice in direct and database marketing since Hughes popularized it, and retailers such as Amazon and Starbucks run tiered, stage-based programs.
**Impact:** Bain & Company's research (Reichheld, "The Loyalty Effect") found that a 5-percentage-point increase in customer retention raised profits by 25% to 95% across the industries studied, because retained customers cost less to serve and buy more over time. Segment-targeted messages avoid spending discounts on users who would have bought anyway.
**Why best:** The alternative — one message to the whole base — over-messages loyal users, under-serves new ones at the moment they decide whether to stay, and notices churn only after it happens. Segmenting by stage and value puts effort where the next action is most likely to change.

Sources: Hughes, "Strategic Database Marketing"; Reichheld, "The Loyalty Effect" (1996); Braze and Amplitude lifecycle documentation

## Steps

### 1. Define the one action that means "active"

Pick the core value action for the product (a purchase, a lesson completed, a message sent) and its natural frequency (daily, weekly, monthly). Every stage below is measured against this action, not logins or app opens.

### 2. Assign every user to one lifecycle stage

| Stage | Rule (example for a weekly product) | Goal | Typical play |
|-------|-------------------------------------|------|--------------|
| New | Signed up < 7 days, core action not done | First value | Onboarding sequence that drives the first core action |
| Activated | Did the core action at least once | Habit | Tips, second-use nudges, setup completion |
| Engaged | Core action in each of the last 4 weeks | Deepen and expand | New features, upgrades, referrals |
| At risk | Was engaged; no core action for 2 cycles | Save | Reason-for-leaving check, value reminder, targeted help |
| Lapsed | No core action for 3+ cycles | Win back | Win-back offer or "what's new" — then stop if no response |

Stages must be mutually exclusive; write each rule so a query can assign it.

### 3. Overlay value tiers with RFM

Score each user 1–5 on Recency, Frequency and Monetary value (quintiles). Group the scores into 3–5 tiers (for example: champions, loyal, promising, needs attention, low value). Combine with stage: an at-risk champion gets a personal outreach; an at-risk low-value user gets an automated email.

### 4. Write a plan per segment

For each stage × tier cell that matters, write: goal, one message, channel, offer (if any), frequency cap, and one success metric (activation rate, 4-week retention, reactivation rate). Skip cells too small to act on.

### 5. Measure with holdouts

Keep a random 5–10% of each segment out of the program. Compare the segment against its holdout so the result shows what the program caused, not what users would have done anyway.

### 6. Re-run assignment on a schedule

Recompute stages and tiers at the product's natural cycle (daily or weekly). Track flows between stages — new → activated rate, engaged → at-risk rate — as the main health dashboard.

## Rules

- Define stages by the core value action, never by logins or opens.
- Every user belongs to exactly one stage at a time.
- Each segment has its own goal and success metric.
- Cap message frequency per user across all programs.
- Measure every program against a holdout.
- Stop messaging lapsed users who don't respond to win-back attempts.

## Examples

**Subscription meal kit:** "Active" = an order delivered. At-risk = engaged users who skipped two weeks. At-risk champions (high RFM) get a call from support asking what changed; at-risk low-tier users get an automated "pause instead of cancel" email. Holdout comparison shows whether the save program actually reduced cancellations.

## Common Mistakes

- **Activity = logins:** a user who opens the app but never buys is not engaged.
- **Discounting everyone:** blanket offers train loyal customers to wait for discounts.
- **Overlapping segments:** a user in three programs gets three conflicting messages.
- **No holdout:** reported "reactivation" includes users who would have come back on their own.
- **Endless win-back:** messaging non-responders forever hurts deliverability and brand.

## When NOT to Use

- Very small user bases (hundreds of users) — talk to customers directly instead.
- One-off purchases with no repeat cycle (e.g., a house sale) — there is no lifecycle to manage.
- Before product-market fit — fix activation in the product first; messaging can't replace missing value.
