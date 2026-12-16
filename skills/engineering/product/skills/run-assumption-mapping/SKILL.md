---
name: run-assumption-mapping
description: Use when a product idea, business case, or plan feels solid and the team is about to build, fund, or launch it — and nobody has written down the beliefs it depends on, which of them would sink it if wrong, or what evidence actually supports them.
source: David J. Bland & Alexander Osterwalder, "Testing Business Ideas" (Wiley, 2019) — assumptions mapping; Marty Cagan, "Inspired" 2nd ed. (2017) — the four big product risks; Rita McGrath & Ian MacMillan, "Discovery-Driven Planning" (HBR, 1995); Jeff Gothelf & Josh Seiden, "Lean UX" (2021); deanpeters/Product-Manager-Skills assumption-mapping, derisk-measurement-advisor (CC BY-NC-SA 4.0)
tags: [assumption-mapping, product-risk, product-discovery, product-manager, risk-reduction, evidence-based-decisions]
related: [write-epic-hypothesis, apply-opportunity-solution-tree, apply-lean-startup-methodology, design-experiment, apply-premortem, apply-pestel-analysis]
---

# Run Assumption Mapping

List every belief an idea depends on, sort them by type of risk, plot them by importance and strength of evidence, and pick the few high-importance, weak-evidence assumptions to test first — each with a named result that would change the decision.

## Why This Is Best Practice

**Adopted by:** Assumptions mapping (David Bland, *Testing Business Ideas*, with Strategyzer) is a standard exercise in lean product discovery; Marty Cagan's four risks (value, usability, feasibility, viability) are the common product-risk frame at SVPG-coached companies; McGrath & MacMillan's discovery-driven planning established the practice of explicit assumption checkpoints.
**Impact:** Making assumptions explicit moves testing effort to the beliefs that would actually kill the idea, instead of to the parts that are easy or comfortable to test; it lets teams stop weak ideas before major investment.
**Why best:** Plans hide their riskiest beliefs inside confident prose; a premortem finds failure modes but not evidence gaps; assumption mapping uniquely combines "how bad if wrong" with "how much do we actually know".

Sources: Bland & Osterwalder, *Testing Business Ideas* (2019); Cagan, *Inspired* (2017); McGrath & MacMillan, HBR (1995); Gothelf & Seiden, *Lean UX* (2021)

## Steps

### 1. Frame the idea and the decision

Write the idea in two sentences and the decision it supports (build, fund, launch, enter market). Assumptions only matter relative to a decision.

### 2. Generate assumptions — "what would have to be true?"

Walk the idea as a story from first contact to long-term use, and at each step ask what must be true. Do it from several roles (user, buyer, builder, seller, operator). Phrase each as a testable claim ("dispatchers reschedule at least weekly"), not a worry.

### 3. Sort by risk type

| Type | Question |
|------|----------|
| Desirability / value | Do customers want it and feel the problem? |
| Usability | Can they use it without help? |
| Feasibility | Can we build and operate it? |
| Viability | Does it work for the business — revenue, cost, channel, legal? |
| Ethics / trust | Could it cause harm or break trust? (add for AI and personal-data products) |

Check every type has entries; an empty column is usually a blind spot. Include boring assumptions ("the team will have time", "legal will approve").

### 4. Rate importance and evidence

- **Importance:** if wrong, does the idea fail?
- **Evidence:** strong = observed or measured behavior; weak = opinion, survey intent, or analogy.

Plot on a 2×2. High importance + weak evidence = **test first** (leap of faith). High + strong = monitor. Low + weak = park. Low + strong = ignore.

### 5. Choose the few and define kill criteria

Pick the top two or three leap-of-faith assumptions. For each, write the cheapest test, the metric, and the result that would make you stop or change the plan — before running it.

### 6. Scan external risks too

For bigger bets, add assumptions about the outside world (regulation, economy, technology shifts) using a PESTEL scan (`apply-pestel-analysis`); mark which to act on now and which to watch.

### 7. Hand off and revisit

Feed the tests into experiments (`design-experiment`) or the epic hypothesis. Re-map after each result; evidence moves assumptions across the grid.

## Rules

- Every assumption is a falsifiable claim.
- Evidence means what people did, not what they said they would do.
- Cover all risk types before rating.
- Kill criteria are written before testing.
- Test the riskiest assumptions first, not the easiest.

## Examples

**Field-service scheduling add-on sold through resellers.** Mapping showed strong evidence that dispatchers felt the pain, but weak evidence that resellers would sell an add-on at the proposed margin — the idea's real leap of faith. Two reseller conversations with a mock price sheet came before any engineering.

**AI claims-drafting assistant.** Ethics/trust assumptions ("adjusters will review rather than rubber-stamp drafts") were rated high importance, weak evidence; a shadow-mode pilot measured edit rates before rollout.

## Common Mistakes

- **Worries instead of claims** ("security might be a problem").
- **Counting survey intent as strong evidence.**
- **Only desirability assumptions** — viability and feasibility kill as many ideas.
- **Testing what's easy** rather than what's important.
- **No kill criteria**, so every result is read as encouraging.

## When NOT to Use

- Imagining how a committed plan could fail — use `apply-premortem`.
- Designing the statistics of a controlled experiment — use `design-experiment`.
- Choosing the MVP format to test a single assumption — use `apply-lean-startup-methodology`.
