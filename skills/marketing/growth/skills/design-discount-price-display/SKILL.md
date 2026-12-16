---
name: design-discount-price-display
description: Use when deciding how to word, size or show a sale price, markdown, coupon or "spend X get Y" offer — choosing amount-off versus percent-off, how deep to discount, how to show the was/now price, whether to add a countdown or stock limit, or checking that a "was" price is legally genuine.
source: US FTC, Guides Against Deceptive Pricing (16 CFR Part 233); EU Price Indication Directive Art. 6a as amended by the Omnibus Directive 2019/2161 (prior price = lowest of the previous 30 days); UK CMA pricing practices guidance; Jonah Berger, "Contagious" (2013) — the Rule of 100; González, Esteva, Roggeveen & Grewal, "Amount off versus percentage off", Journal of Business Research (2016); Guha et al., discount reframing against the sale price, Journal of Marketing Research (2018); Cao, Hui & Xu, "When discounts hurt sales", Information Systems Research (2018); Hmurovic, Lamberton & Goldsmith, time-scarcity promotions online, Journal of Marketing Research (2022); Biraglia, Usrey & Ulqinaku, "The downside of scarcity", Psychology & Marketing (2021); checkout-page/ecommerce-skills discounts (MIT)
tags: [discount-framing, sale-pricing, reference-price, coupon-design, price-promotion, scarcity-messaging, pricing-psychology]
related: [design-promotional-campaign, review-pricing-change, design-pricing-strategy, design-offer-value-stack, apply-framing-effect-awareness, run-ab-test]
---

# Design Discount Price Display

Present a price reduction so it is legally genuine, sized to avoid signalling low quality, and framed in the unit (amount or percent) that makes the saving look largest — before anyone argues about whether to discount at all.

## Why This Is Best Practice

**Adopted by:** Reference-price rules are codified by the US FTC, the EU Omnibus Directive and the UK CMA. The "Rule of 100" (percent below 100, amount above) is standard retail and copywriting practice popularised by Jonah Berger and supported by experimental pricing research.
**Impact:** The same saving can look larger or smaller depending only on its framing; fake "was" prices trigger enforcement and class actions; and research on daily-deal markets found that very deep discounts can reduce sales by signalling poor quality (Cao et al., 2018). Quantity-limited scarcity ("only 500") can provoke anger and brand switching among those who miss out (Biraglia et al., 2021).
**Why best:** Teams usually default to "X% off" everywhere and add a countdown. Choosing the frame by price level and keeping the reference price honest costs nothing and removes both legal risk and wasted margin.

Sources: FTC 16 CFR 233; EU Directive 2019/2161; UK CMA; Berger (2013); González et al. (2016); Guha et al. (2018); Cao et al. (2018); Hmurovic et al. (2022); Biraglia et al. (2021)

## Steps

### 1. Verify the reference price

The struck-through or "was" price must be a price genuinely charged for a meaningful period. In the EU it must be the lowest price of the prior 30 days. If the local rule is unclear, say so and use a safer frame ("introductory price", "bundle saves $X").

### 2. Compute the numbers

With full price `P` and sale price `S`: saving `D = P − S`; percent off `D / P`; percent higher `D / S`. Example: P 90, S 60 → D 30, 33% off, full price is 50% higher.

### 3. Check the depth

Very deep discounts signal low quality, especially for unknown brands or goods whose quality is hard to judge before buying. Treat roughly 40%+ as a warning zone: prefer a smaller discount plus a gift, bundle or free shipping. Exception: declared clearance or closing-down sales.

### 4. Choose the frame by the Rule of 100

- Full price ≥ 100 currency units → show the **amount** ("$120 off").
- Full price < 100 → show the **percentage** ("30% off").
It is the size of the printed number that matters, so the rule holds across currencies.

### 5. Show was and now together

Put the full price next to the sale price so the subtraction is easy, and keep the same price ending ($26.75 → $16.75 rather than $16.99) so the difference reads cleanly.

### 6. Design coupons by scope

- Store-wide coupon → percent ("everything 15% off") — invites "the more I buy, the more I save."
- Product- or brand-specific coupon → amount ("$5 off this kettle") — makes the loss of not using it concrete.
- If coupons stack on markdowns, re-run the depth check on the combined saving.

### 7. State the condition first

"Spend $100, get $20 off" reads as a reward; "$20 off when you spend $100" reads as a restriction.

### 8. Limit by time, never by fake quantity

Use a short, real deadline (24–72 h) with a stated reason and timezone. Online, time limits mainly drive awareness and visits, so do not rely on the deadline alone. Avoid stock-count scarcity unless the count is real — invented scarcity is both deceptive and backfires.

### 9. Test

A/B test framing on traffic large enough to detect the difference, and judge on revenue and margin per visitor, not conversion alone.

## Rules

- Never show a reference price that was not genuinely charged.
- Percent below 100, amount at or above 100.
- Prefer added value over discounts deeper than about 40%.
- Show full and sale price side by side.
- Deadlines must be real; scarcity counts must be real.

## Examples

**$249 jacket, $199 sale:** Show "$50 off — was $249, now $199", not "20% off".

**$18 candle, $12 sale:** Show "33% off", not "$6 off". If showing "was X% higher" framing, it would read "full price 50% higher" — only use it when that number is under 100%.

**60% clearance on a new brand:** Cut to 30% plus a free gift; the original depth signals a defect.

## Common Mistakes

- **Inflated "compare at" prices** that were never charged — illegal in many markets.
- **Percent-off on big-ticket items**, making a large saving look small.
- **Permanent countdown timers** that reset on reload.
- **Deep discounting to rescue weak demand**, which teaches customers to wait for sales.
- **Mismatched price endings** that make the saving hard to compute.

## When NOT to Use

- Deciding whether a price change or discount program should exist at all — use `review-pricing-change`.
- Planning the whole sale event, timing and channels — use `design-promotional-campaign`.
- Building the offer itself (bonuses, guarantees) — use `design-offer-value-stack`.
