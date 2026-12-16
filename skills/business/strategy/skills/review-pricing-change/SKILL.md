---
name: review-pricing-change
description: Use when a specific pricing move is on the table — a price increase, new premium tier, paid add-on, discount, or change of pricing metric — and the team must decide whether to ship it, to whom, and how, based on its effect on revenue per customer, conversion, churn, expansion, and payback rather than on a competitor's price or a hunch.
source: Thomas Nagle & Georg Müller, "The Strategy and Tactics of Pricing", 6th ed. 2018 (breakeven sales analysis); Michael Marn & Robert Rosiello, "Managing Price, Gaining Profit", HBR 1992; Madhavan Ramanujam & Georg Tacke, "Monetizing Innovation", 2016; Patrick Campbell / ProfitWell (Paddle) pricing research; deanpeters/Product-Manager-Skills finance-based-pricing-advisor (CC BY-NC-SA 4.0)
tags: [pricing-change, price-increase, breakeven-analysis, churn-risk, saas, product-manager, monetization]
related: [design-pricing-strategy, calculate-cac-ltv, calculate-customer-lifetime-value, run-ab-test, review-feature-investment, write-product-sunset-announcement]
---

# Review a Pricing Change

Model a proposed pricing move end to end — revenue lift, the volume or churn it can afford to lose, conversion, expansion, and payback — segment by segment, then decide ship, test, or stop and how to roll it out.

## Why This Is Best Practice

**Adopted by:** Breakeven sales analysis for price changes is the standard method in Nagle & Müller's *The Strategy and Tactics of Pricing*, the reference pricing text; Simon-Kucher (Ramanujam & Tacke) and SaaS pricing practitioners (ProfitWell) evaluate changes by segment, with grandfathering and staged rollout.
**Impact:** Marn & Rosiello (McKinsey, HBR 1992) showed that small improvements in price realization have a disproportionately large effect on operating profit compared with equal improvements in volume or cost — which also means a mispriced change is costly in both directions.
**Why best:** Copying a competitor or raising prices "because we're underpriced" ignores how much volume the change can afford to lose. Breakeven analysis gives a concrete threshold to test against evidence.

Sources: Nagle & Müller (2018); Marn & Rosiello, HBR (Sept–Oct 1992); Ramanujam & Tacke (2016)

## Steps

### 1. Pin down the change and the baseline

Current price and packaging, ARPU/ARPA, trial-to-paid or win rate, monthly logo and revenue churn, net revenue retention, CAC and payback. State the exact proposed change and who it applies to (new customers only, everyone, a segment).

### 2. Classify the change type

| Type | Main risk to model |
|------|-------------------|
| Price increase | Conversion drop, churn of existing customers |
| New premium tier | Upsell take rate, cannibalization of current tier |
| Paid add-on (previously free) | Backlash, churn among users of that feature |
| Discount (annual, volume, promo) | Revenue given away vs cash flow or deal size gained |
| Pricing-metric change (seats → usage) | Winners and losers among existing customers |

### 3. Compute the breakeven volume change

For a price change ΔP (as a fraction of price) with contribution margin CM (as a fraction):

- Breakeven sales change = −ΔP ÷ (CM + ΔP)

Example: a 10% increase at 80% margin can lose up to 0.10 ÷ 0.90 ≈ 11% of volume and still earn the same contribution. A 10% discount at the same margin needs about 14% more volume to break even. Compare this threshold to evidence of price sensitivity.

### 4. Gather evidence of sensitivity

Win/loss reasons mentioning price, churn reasons, discount frequency, competitor alternatives, willingness-to-pay research (Van Westendorp or conjoint where available), and past price changes. Estimate a low / expected / high conversion and churn effect.

### 5. Model by segment

Run steps 3–4 separately for segments that differ (SMB vs enterprise, monthly vs annual, heavy vs light users). A change that is fine on average can push one segment past breakeven.

### 6. Check expansion and unit economics

Does the change create or block upgrade paths? Effect on LTV:CAC and CAC payback — higher ARPU shortens payback; lower conversion raises effective CAC.

### 7. Decide the rollout

- **Ship** — expected case clearly above breakeven in every material segment.
- **Test** — result hinges on conversion sensitivity: test on new customers or a region first.
- **Stop** — expected case below breakeven, or a key segment would churn.

Specify: who is grandfathered and for how long, notice period for existing customers, sales and support talking points, and the metrics plus thresholds that would trigger a rollback.

## Rules

- Always compute the breakeven volume change before debating.
- Model segments separately; averages hide the losers.
- Use contribution margin, not revenue.
- Existing customers need notice, rationale, and usually a grandfathering decision.
- Agree rollback triggers before launch.

## Examples

**Pro plan $49 → $59 per seat (~20%):** At ~85% margin, breakeven volume loss ≈ 0.20 ÷ 1.05 ≈ 19%. Price rarely appeared in loss reasons; annual customers had low churn. Decision: ship to new customers now; existing monthly customers at next renewal with 60 days' notice; rollback if trial-to-paid falls more than 15% over two months.

**Usage-based metric change:** Modeled bill impact per account; 12% of accounts would pay over 40% more. Decision: add a cap for current customers during year one and an onboarding call for the most affected accounts.

## Common Mistakes

- **Copying a competitor's price** without your own breakeven.
- **Ignoring existing customers** — modeling only new-customer conversion.
- **Discounts justified by "more deals"** without checking the volume needed.
- **Averaging across segments.**
- **No rollback criteria.**

## When NOT to Use

- Designing a pricing model or architecture from scratch — use `design-pricing-strategy`.
- Running the controlled price test itself — use `run-ab-test`.
- Calculating unit economics in general — use `calculate-cac-ltv`.
