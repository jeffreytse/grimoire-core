---
name: apply-prioritization-framework
description: Use when a team must rank a backlog, roadmap, or set of initiatives and is arguing about which scoring method to use (RICE, ICE, WSJF, Kano, value vs. effort, MoSCoW), when the current framework produces rankings nobody trusts, or when prioritization keeps defaulting to whoever is loudest.
source: Sean McBride / Intercom, "RICE — Simple prioritization for product managers" (2016); Sean Ellis, ICE scoring ("Hacking Growth", 2017); Don Reinertsen, "The Principles of Product Development Flow" (2009) cost of delay; Scaled Agile Framework, WSJF; Noriaki Kano (1984); Dai Clegg, MoSCoW (DSDM, 1994); deanpeters/Product-Manager-Skills prioritization-advisor (CC BY-NC-SA 4.0)
tags: [prioritization, rice, wsjf, cost-of-delay, product-manager, backlog-ranking, decision-transparency]
related: [apply-kano-model, apply-pareto-prioritization, design-now-next-later-roadmap, run-backlog-refinement, calculate-decision-expected-value, apply-opportunity-solution-tree]
---

# Apply Prioritization Framework

Select the prioritization method that fits the decision, the product's stage, and the data you actually have — then apply it transparently and treat its output as an input to judgment, not a verdict.

## Why This Is Best Practice

**Adopted by:** RICE (Intercom), ICE (growth teams), WSJF/cost of delay (SAFe and lean product development per Reinertsen), Kano (customer-satisfaction research), and MoSCoW (DSDM) are the standard prioritization methods taught in product-management and agile curricula.
**Impact:** A shared, explicit method replaces HiPPO and loudest-voice decisions with reasoning stakeholders can inspect and challenge; matching the method to the data avoids precise-looking scores built on guesses.
**Why best:** No single framework fits every situation — RICE needs reach data, WSJF needs a sense of time-criticality, Kano needs customer research. Choosing deliberately is better than forcing one method everywhere or switching methods to get the answer someone wants.

Sources: McBride, Intercom blog (2016); Ellis & Brown, *Hacking Growth* (2017); Reinertsen, *Principles of Product Development Flow* (2009); SAFe WSJF article; Kano et al. (1984); DSDM Atern handbook (MoSCoW)

## Steps

### 1. Name the decision

What is being ranked (bugs, features, epics, bets), at what level (sprint, quarter, portfolio), and who must accept the result? A sprint ordering and a portfolio funding choice need different tools.

### 2. Assess context

- **Stage:** pre-product-market-fit (high uncertainty, little data) vs. growth/mature (usage data available).
- **Data:** do you have reach and conversion numbers, or only opinions?
- **Time pressure:** do some items lose value fast if delayed (deadlines, competitive windows)?
- **Stakeholders:** do you need consensus, or a defensible rationale for one decider?

### 3. Match the framework

| Situation | Use | Why |
|-----------|-----|-----|
| Growth stage, usage data, many comparable features | **RICE** (Reach × Impact × Confidence ÷ Effort) | Rewards breadth; confidence term penalizes guesses |
| Early stage, fast experiments, little data | **ICE** (Impact, Confidence, Ease) | Lightweight; good for growth-experiment queues |
| Items differ in urgency or delay costs; flow-based teams | **WSJF / cost of delay ÷ duration** | Makes the cost of waiting explicit |
| Deciding which features delight vs. are table stakes | **Kano** (`apply-kano-model`) | Uses customer research on satisfaction |
| Fixed-scope release with a deadline | **MoSCoW** | Clear must/should/could/won't for scope negotiation |
| Quick triage of a long list with a workshop | **Value vs. effort 2×2** | Fast, visual, good first pass |
| Choosing which problems (not features) to pursue | Opportunity scoring on an opportunity solution tree | Keeps prioritization at the problem level |

### 4. Define the scales before scoring

Write what each score means (e.g., Impact 3 = "massive", 0.25 = "minimal"; Confidence 100% = measured, 50% = anecdotal). Agree on them before anyone scores, so scores aren't reverse-engineered.

### 5. Score as a group and show the work

Score with product, engineering, and design together; record the reasoning and evidence per score in the same sheet.

### 6. Sanity-check and decide

Read the ranked list. Where the ranking contradicts strategy or obvious judgment, discuss why — the disagreement usually exposes a missing factor or a bad estimate. The decision-maker makes the call and records any override with its reason.

### 7. Re-score on a cadence

Revisit when data changes or each planning cycle. Don't switch frameworks mid-cycle to get a preferred answer.

## Rules

- Pick the framework from the decision and the data, not from habit.
- Define scales before scoring.
- Scores are an aid to judgment; overrides are allowed but must be written down.
- Use one framework per decision; mixing scores across methods is meaningless.
- Include a confidence or evidence factor whenever inputs are guesses.

## Examples

**Seed-stage B2B, 40-item backlog, no usage data, loud enterprise prospect.** RICE would be false precision. The team used ICE for experiments and a value-vs-effort 2×2 for features, with an explicit rule that single-customer requests score Confidence low until a second customer asks.

**Platform team with regulatory deadlines.** WSJF surfaced that a compliance item with a fixed date had a high cost of delay despite low user value; it moved ahead of two popular features.

## Common Mistakes

- **False precision** — RICE to two decimal places on guessed reach numbers.
- **Framework shopping** — switching methods until the favored item wins.
- **Scoring alone** — the PM's spreadsheet becomes the PM's opinion with math.
- **Ignoring effort uncertainty** — engineering never estimates the E.
- **Treating the score as the decision** and refusing all overrides.

## When NOT to Use

- Ranking causes or defects by measured impact — use `apply-pareto-prioritization`.
- Comparing bets with explicit probabilities and payoffs — use `calculate-decision-expected-value`.
- Deciding which customer problem to work on through discovery — use `apply-opportunity-solution-tree`.
