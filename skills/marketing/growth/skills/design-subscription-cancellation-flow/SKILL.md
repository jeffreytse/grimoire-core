---
name: design-subscription-cancellation-flow
description: Use when building or revising the in-product cancellation path for a subscription — adding an exit survey, deciding which save offer (pause, downgrade, discount, help) to show for which reason, or fixing a flow that either lets avoidable cancellations through with no learning or traps customers in a maze that breeds complaints and chargebacks.
source: FTC, Restore Online Shoppers' Confidence Act (ROSCA, 15 U.S.C. §§8401–8405) and FTC negative-option enforcement guidance; California Automatic Renewal Law (Bus. & Prof. Code §17600 et seq., online-cancellation requirement); EU Consumer Rights Directive 2011/83/EU as amended by Directive (EU) 2023/2673 (withdrawal function); Nick Mehta et al., "Customer Success" (Wiley, 2016); coreyhaines31/marketingskills churn-prevention (MIT)
tags: [churn-reduction, cancellation-flow, save-offers, exit-survey, subscription-retention, consumer-protection]
related: [diagnose-customer-churn, prevent-involuntary-churn, prevent-dark-patterns, design-customer-success-program, design-customer-lifecycle-segmentation]
---

# Design Subscription Cancellation Flow

Turn the cancel button into a short, honest sequence — ask why, offer one relevant alternative matched to that reason, then cancel cleanly — so you save customers whose problem has a fix, learn from the rest, and never trap anyone.

## Why This Is Best Practice

**Adopted by:** Subscription businesses commonly use reason-based exit surveys with targeted alternatives (pause, downgrade, support) — the customer-success discipline treats the cancel moment as the last chance to solve a fixable problem. Regulators set the boundary: ROSCA and FTC enforcement require simple cancellation mechanisms for online subscriptions, California's Automatic Renewal Law requires online cancellation for online sign-ups, and the EU requires a clearly labelled withdrawal function for distance contracts.
**Impact:** Many cancellations are about a temporary need, a price mismatch, or a solvable problem — a pause or downgrade keeps the relationship. Exit-survey data is also one of the cheapest sources of churn insight.
**Why best:** Generic "Are you sure?" prompts save few customers and teach nothing; obstruction ("call us to cancel", endless screens) creates legal risk, chargebacks, and public backlash. One reason-matched offer balances retention and respect.

Sources: FTC ROSCA and negative-option guidance; California ARL; EU Directive 2011/83/EU and 2023/2673; Mehta et al., *Customer Success* (2016); coreyhaines31/marketingskills churn-prevention (MIT)

## Steps

### 1. Map the current path and the rules

Document every screen from "Cancel" to confirmation, and the legal requirements in your markets (online cancellation where sign-up was online, no extra hurdles, clear confirmation). Measure current cancel attempts, completions, and saves.

### 2. Ask one required reason question

Offer 6–8 mutually exclusive reasons plus "Other" with free text — for example too expensive, not using it enough, missing a feature, switching to a competitor, technical problems, temporary or seasonal need, business closed. One question, one screen.

### 3. Map each reason to one alternative

| Reason | Primary alternative |
|---|---|
| Too expensive | Downgrade to a cheaper plan, or a time-limited discount |
| Not using it enough | Pause for 1–3 months, or a guided setup session |
| Missing a feature | Show workaround or honest roadmap status |
| Technical problems | Route to priority support immediately |
| Temporary need | Pause |
| Switching / business closed | No offer — ask one learning question and let them go |

Show at most one primary alternative (and optionally one fallback). Never present an offer as the only way forward.

### 4. Keep the exit obvious at every step

Every screen has a clearly labelled "Continue cancelling" action of equal prominence. No forced calls, chats, or emails unless the customer chooses them.

### 5. Confirm clearly

State exactly when access ends, what happens to data, whether any refund applies, and send a confirmation email. Make reactivation one click.

### 6. Follow up appropriately

Send a short, respectful win-back sequence later tied to their reason (for example, notify when the missing feature ships). Respect opt-outs.

### 7. Review the data monthly

Track save rate by reason and offer, the share of saved customers who cancel again within 90 days, and reason trends. Feed recurring reasons to product and pricing owners.

## Rules

- Cancelling online is always possible in as few steps as signing up.
- One reason question; one matched offer.
- Discounts are targeted and time-limited, not a reflex.
- The cancel path stays visible on every screen.
- Saved customers are tracked for re-churn, not counted as permanent wins.

## Examples

**Fitness app:** 30% of cancellations cited "not using it right now". Adding a three-month pause option for that reason only kept a meaningful share of those members, most of whom resumed; the price-reason discount was retired after showing high re-churn.

**B2B tool trap fixed:** Cancellation required emailing support. Replacing it with an in-app flow (reason, matched alternative, confirm) cut chargebacks and still produced better churn data.

## Common Mistakes

- **Obstruction** — hidden buttons, phone-only cancellation, guilt-trip copy.
- **Same discount for everyone**, training users to threaten cancellation.
- **No pause option** for seasonal or temporary reasons.
- **Ignoring the survey data** after collecting it.
- **Counting saves without tracking re-churn.**

## When NOT to Use

- Failed-payment churn — use `prevent-involuntary-churn`.
- You do not yet know why customers leave — start with `diagnose-customer-churn`.
- Enterprise contracts cancelled through account managers and notices — use renewal and success playbooks.
