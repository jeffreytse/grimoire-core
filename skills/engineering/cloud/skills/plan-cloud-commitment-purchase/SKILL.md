---
name: plan-cloud-commitment-purchase
description: Use when deciding whether, how much, and for how long to buy AWS Savings Plans or Reserved Instances, Azure Reservations or Savings Plans, or Google Cloud committed use discounts — or when commitments are expiring, under-utilized, or a recommendation tool suggests a large purchase.
source: FinOps Foundation, FinOps Framework — "Rate Optimization" capability and commitment-based discount guidance; AWS docs — Savings Plans and Reserved Instances (coverage and utilization reports); Microsoft Azure docs — Reservations and Azure savings plan for compute; Google Cloud docs — committed use discounts; J.R. Storment & Mike Fuller, "Cloud FinOps" (2nd ed., O'Reilly, 2023); OptimNow/cloud-finops-skills commitment-check (CC-BY-SA-4.0)
tags: [finops, savings-plans, reserved-instances, committed-use-discounts, cloud-cost, rate-optimization]
related: [optimize-cloud-spend, calculate-cloud-costs, calculate-total-cost-of-ownership]
---

# Plan Cloud Commitment Purchase

Size cloud commitments to the stable baseline of usage that will survive the term, layer purchases over time, and verify coverage and utilization — so discounts are captured without paying for capacity you stop using.

## Why This Is Best Practice

**Adopted by:** The FinOps Foundation framework treats commitment-based discounts as a core rate-optimization capability measured by coverage and utilization; AWS, Azure, and Google Cloud each publish coverage/utilization reporting and purchase recommendations; Storment & Fuller's *Cloud FinOps* describes the baseline-and-ladder approach.
**Impact:** Commitments are usually the largest single rate lever for steady compute, but an unused commitment is pure waste: you pay for it whether or not you use it. Buying from a recommendation tool's look-back window after a temporary spike, or just before a migration, locks in that waste for one to three years.
**Why best:** Buying to the minimum stable baseline, in staggered tranches, captures most of the discount on usage that will certainly exist while keeping flexibility for change — a better risk/return than either no commitments or maximum coverage.

Sources: FinOps Foundation Framework; AWS, Azure, and Google Cloud commitment docs; Storment & Fuller, *Cloud FinOps* (2023); OptimNow/cloud-finops-skills

## Steps

### 1. Clean up before committing

Right-size, delete idle resources, and schedule non-production shutdowns first (see `optimize-cloud-spend`). Committing before cleanup locks in waste. If much of the spend has no clear owner via tags or accounts, fix allocation first.

### 2. Establish the stable baseline

Plot hourly (or daily) eligible usage for the last 3–6 months per scope (service, region, family, or compute spend). The baseline is the level usage rarely drops below — near the minimum, not the average. Exclude known one-off spikes.

### 3. Adjust for the future

Subtract planned decommissions, migrations (to containers, serverless, another region or provider, or new instance generations), and architecture changes during the term. Add only growth that is contractually or structurally certain.

### 4. Choose the instrument by flexibility needed

- Broad, flexible instruments (AWS Compute Savings Plans, Azure savings plan for compute, spend-based CUDs) for workloads likely to change family, region, or service.
- Specific instruments (EC2 Instance Savings Plans, Standard RIs, Azure Reservations, resource-based CUDs) for very stable, well-defined workloads, at a deeper discount.
- Shorter terms and no-upfront payment preserve flexibility; longer terms and upfront payment increase discount. Check provider-specific exchange, cancellation, or resale options.

### 5. Buy in tranches

Commit to a portion of the baseline now (often well below 100% of it), then add tranches monthly or quarterly as usage proves stable. Staggered purchases also stagger expiry dates, avoiding a single cliff.

### 6. Monitor utilization and coverage

Utilization (how much of what you bought is used) should stay very high; coverage (share of eligible usage covered) is the growth lever. Alert on utilization drops and on expirations at least 60–90 days ahead.

### 7. Model the downside

State what happens if usage falls or grows by, say, 20%: unused commitment cost versus discount missed. Get finance to agree on the risk appetite and payment option.

## Rules

- Optimize usage before committing to it.
- Size to the stable minimum baseline, not the average or a recommendation tool's default.
- Account for planned migrations and decommissions during the term.
- Prefer flexible instruments when change is likely.
- Ladder purchases; never let large commitments expire on one date unplanned.
- Track utilization and coverage continuously.
- Get current discount rates from the provider's pricing pages or calculators, not memory.

## Examples

**Avoided lock-in:** A recommendation tool suggested a 3-year commitment covering 90% of last month's EC2 spend. Hourly data showed that month included a two-week data backfill, and a container migration was planned in six months. The team bought a 1-year Compute Savings Plan at about half of the stable minimum and added a tranche after the migration settled.

**Expiry cliff:** All reservations had been purchased in one quarter three years earlier and were about to expire together. The team renewed in three monthly tranches sized to the current baseline, smoothing future expiry dates.

## Common Mistakes

- **Committing to average usage**, leaving commitments idle at night or on weekends.
- **Buying before right-sizing**, locking in oversized instances.
- **Ignoring planned migrations** within the term.
- **One big purchase**, creating a single expiry cliff.
- **Watching coverage but not utilization.**

## When NOT to Use

- Highly variable, short-lived, or experimental workloads — on-demand or spot fits better.
- Early-stage products with no stable usage history.
- Negotiating enterprise agreements (EDP, MACC) — a contract negotiation, not a commitment-sizing exercise.
