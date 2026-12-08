---
name: design-promotional-campaign
description: Use when planning a short, time-limited campaign or event — a sale, launch week, holiday promotion, flash deal, or limited drop — and the campaign needs a clear goal, a reason to act now, and a way to tell whether it created extra sales or just moved them earlier.
source: Robert Cialdini, "Influence" (scarcity principle); Worchel, Lee & Adewole (1975), Journal of Personality and Social Psychology; Kohavi, Tang & Xu, "Trustworthy Online Controlled Experiments" (2020) — holdout measurement
tags: [promotional-campaign, scarcity, event-marketing, incremental-lift, flash-sale, campaign-planning]
related: [design-customer-lifecycle-segmentation, run-ab-test, run-growth-experiment, design-pricing-strategy, design-email-marketing-campaign]
---

# Design Promotional Campaign

Plan a short burst campaign around one goal, a genuine reason to act now, and a holdout that measures the extra results it caused.

## Why This Is Best Practice

**Adopted by:** Time-boxed promotions with explicit deadlines or limited quantities are standard across retail and e-commerce — Amazon Prime Day, Alibaba's Singles' Day (11.11), Black Friday events, and limited "drops" in fashion and gaming. Holdout or control-group measurement of campaigns is standard practice at companies with mature experimentation programs (Microsoft, Amazon, Booking.com), as documented by Kohavi, Tang & Xu.
**Impact:** Worchel, Lee & Adewole (1975) found that identical cookies were rated more desirable when presented in a jar holding two than in a jar holding ten — and more desirable still when the supply had just dropped — showing that scarcity alone raises perceived value. Without a holdout, campaign reports routinely count sales that would have happened anyway, overstating return.
**Why best:** The alternatives — always-on discounts, or campaigns judged by total sales during the window — erode price perception and hide pull-forward (customers who simply bought earlier). A single goal, a real deadline, and holdout measurement make the campaign both effective and honestly evaluated.

Sources: Cialdini, "Influence: The Psychology of Persuasion"; Worchel, Lee & Adewole, "Effects of supply and demand on ratings of object value," JPSP 32 (1975); Kohavi, Tang & Xu, "Trustworthy Online Controlled Experiments" (2020)

## Steps

### 1. Set one goal and one metric

Choose one: acquire new customers, reactivate lapsed ones, clear inventory, launch a product, or lift order value. Write the target as a number ("1,500 first-time buyers in 7 days"). A campaign chasing all goals optimizes none.

### 2. Pick the target segment

Name who it's for — new visitors, lapsed customers, top-tier loyalists — using lifecycle segments (`design-customer-lifecycle-segmentation`). Exclude segments the offer would only subsidize (e.g., loyal customers who buy at full price).

### 3. Build a genuine reason to act now

| Lever | Example | Rule |
|-------|---------|------|
| Deadline | "Ends Sunday midnight" | Real and enforced — no silent extensions |
| Limited quantity | "500 units" | Show remaining stock only if true |
| Exclusivity | Members-only early access | The excluded group must actually be excluded |
| Event moment | Anniversary, holiday, launch | Tie to a date users already notice |

Fake scarcity (countdown timers that reset, "only 2 left" that never changes) breaks trust and may breach consumer-protection law.

### 4. Design the mechanic and guardrails

Choose the offer (discount, bundle, gift, free shipping, loyalty points). Set budget caps, per-customer limits, margin floor, and stock and server capacity for peak load. Write the rules a customer sees in one short paragraph.

### 5. Plan the timeline

Warm-up (tease, waitlist, add-to-cart reminders) → launch spike → mid-campaign reminder → last-chance push → close. Assign an owner and date to each step.

### 6. Hold out a control group

Randomly exclude 5–10% of the target segment from all campaign messages. Incremental lift = campaign group result − holdout result.

### 7. Review within two weeks of close

Report incremental lift, cost per incremental customer or order, margin impact, and pull-forward: compare sales in the 2–4 weeks after the campaign with the normal baseline. Record what to repeat and what to drop.

## Rules

- One primary goal per campaign.
- Scarcity must be real: deadlines end on time, stock counts are true.
- Exclude customers the offer would only subsidize.
- Every campaign has a holdout group.
- Judge success by incremental lift, net of pull-forward, not by total sales in the window.

## Examples

**Reactivation sale:** Goal: 800 lapsed customers place an order in 5 days. Offer: free shipping plus a 15% code, valid 5 days, one use per customer. 10% of lapsed customers held out. Result: 9.1% of messaged lapsed customers ordered vs 3.4% of the holdout — lift of 5.7 points; sales in the following month returned to baseline, so little pull-forward.

## Common Mistakes

- **Total sales as the scorecard:** counts customers who would have bought anyway.
- **Perpetual "limited time" offers:** customers learn to wait for the next sale.
- **No capacity planning:** the site or warehouse fails at the spike.
- **Ignoring the post-campaign dip:** pull-forward makes a flat month look like a win.
- **Too many goals:** the offer, audience and message pull in different directions.

## When NOT to Use

- Building long-term habits or retention — use lifecycle programs, not bursts.
- Premium brands where discounting damages positioning — use exclusivity or launches instead of price cuts.
- When stock, margin or operations can't absorb a demand spike.
