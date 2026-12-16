---
name: plan-product-lifecycle-play
description: Use when a product or product line is maturing or fading — flat or falling revenue, rising support or component costs, competitors redefining the category, or a team pushing to "rebuild it" — and you must decide whether to extend it, replace it with a successor, or retire it, rather than just worry about it.
source: Theodore Levitt, "Exploit the Product Life Cycle", HBR 1965; Raymond Vernon, "International Investment and International Trade in the Product Cycle", Quarterly Journal of Economics 1966; Philip Kotler & Kevin Keller, "Marketing Management" (product life-cycle strategies); Everett Rogers, "Diffusion of Innovations", 5th ed. 2003; Adam Osborne case (Osborne effect); deanpeters/Product-Manager-Skills lifecycle-play-advisor, product-lifecycle-plays (CC BY-NC-SA 4.0)
tags: [product-lifecycle, product-strategy, extension, product-replacement, product-retirement, product-manager, portfolio-decision]
related: [plan-product-sunset, apply-ansoff-matrix, apply-diffusion-of-innovations, apply-sunk-cost-discipline, plan-tiered-product-launch, apply-premortem]
---

# Plan a Product Lifecycle Play

Diagnose where the product really sits in its life cycle and what is driving the pressure, then pick the cheapest play that addresses it — extend, replace, or retire — with the play's specific risks written down.

## Why This Is Best Practice

**Adopted by:** The product life cycle (introduction, growth, maturity, decline) and stage-specific strategies are core marketing doctrine since Levitt (HBR 1965) and are taught in Kotler & Keller's *Marketing Management*, the standard marketing text; portfolio and product-line reviews built on it are standard in consumer goods, industrial, and technology companies.
**Impact:** Revenue lags the real inflection; asking stage-transition questions per marketing-mix lever catches decline before the chart does. Testing extension first avoids expensive replacements that were not needed.
**Why best:** Teams default to the exciting play (a rebuild) or to inertia. Naming the pressure source — demand, cost, or capability — prevents supply-side problems ("our costs are bad") from masquerading as customer needs and choosing a play that doesn't fix them.

Sources: Levitt, HBR (Nov 1965); Vernon, QJE (1966); Kotler & Keller, *Marketing Management*; Rogers, *Diffusion of Innovations* (2003)

## Steps

### 1. State the trigger

What made someone think something must change, and is it internal (cost, component end-of-life, architecture limits) or external (customers, competitors, regulation)? The trigger type predicts the likely play.

### 2. Diagnose the stage with transition questions

Ask one question per lever; "yes" answers indicate the product has crossed from maturity into decline:

| Lever | Question |
|-------|----------|
| Objective | Is defending share still profitable? |
| Competition | Are loyalty efforts no longer retaining customers? |
| Product | Are legacy support costs becoming unsustainable? |
| Promotion | Should we run migration rather than loyalty campaigns? |
| Place | Are some channels losing money? |
| Price | Are bundles and value-adds losing effectiveness? |

Record which came back yes; the pattern matters more than the count.

### 3. Name the pressure source

| Pressure | Signal | Points toward |
|----------|--------|---------------|
| Demand-side | Needs shifted, segments moved, competitors differentiated | Extend — if the core still solves a real problem |
| Supply/cost-side | Component EOL, production or support cost, strategy shift | Replace — the problem is your economics |
| Capability-side | Technology obsolete, architecture or regulation limit | Replace or retire — depends on whether the need survives |

Say supply-side pressure out loud — it changes what success looks like.

### 4. Test extension first

Extension (new variant, added capability, repackage, new segment) is the cheapest play. Ask: Is there a segment a variant could serve? A need an added capability meets without re-architecture? A repackage or rebrand that reaches a new buyer? A channel not yet used? If all are no, record why — that is the case for a bigger play.

### 5. If replacing, write the risk register before committing

Replacement means a launch and a retirement at once. Register each hazard with likelihood, impact, owner, and mitigation:
1. Successor launched but not adopted (go-to-market failure).
2. Late entry lets competitors define the category.
3. Internal misalignment between R&D, marketing, and sales.
4. External shocks (backlash, safety, macro).
5. New regulatory obligations triggered by the successor.
6. Cannibalization — the two products fight each other.
7. Botched exit of the old product.
8. Osborne effect — announcing the successor stalls sales of the current product.

### 6. If retiring, hand off

Run `plan-product-sunset` for the go/no-go, sequencing, and gates. The goal becomes losing the product without losing the customer.

### 7. Run it across the line

For a product line, diagnose each product, then check interactions: does extending one cannibalize another? Does retiring one strand customers of a bundle?

### 8. Record the decision

One paragraph: stage, pressure source, chosen play, why the cheaper plays were rejected, top risks, and the signal that would make you revisit.

## Rules

- Diagnose stage and pressure before choosing a play.
- Default to the cheapest play that addresses the actual pressure.
- Replacement requires a written risk register including the old product's exit.
- Don't let sunk cost or excitement drive the call.

## Examples

**On-prem reporting product, flat revenue:** Four yes answers (support cost, loyalty failing, channel losses, migration over loyalty); pressure cost-side; extension tested (cloud variant needs re-architecture → no). Play: replace with the cloud product; risk register flagged cannibalization and Osborne effect, so the successor was announced only when orderable.

**Consumer app feature in decline:** Demand-side pressure; a new segment (small teams) wanted a variant → extend with a team plan instead of rebuilding.

## Common Mistakes

- **Choosing the play first** and back-filling the diagnosis.
- **Treating cost pressure as a customer need** — "we must rebuild" without saying why.
- **Skipping extension** because it isn't exciting.
- **Replacement without an exit plan** for the old product.
- **Announcing the successor too early.**

## When NOT to Use

- Choosing new growth directions for a healthy product — use `apply-ansoff-matrix`.
- Executing an agreed retirement — use `plan-product-sunset`.
- Launching the successor — use `plan-tiered-product-launch`.
