---
name: apply-opportunity-solution-tree
description: Use when a stakeholder arrives with a solution ("we need a mobile app", "add dashboards") instead of a problem, when the team keeps debating features without agreeing on the outcome they serve, or when discovery findings pile up and nobody can say which customer need to work on next.
source: Teresa Torres, "Continuous Discovery Habits" (2021); Teresa Torres, "Opportunity Solution Trees" (Product Talk, 2016); deanpeters/Product-Manager-Skills opportunity-solution-tree (CC BY-NC-SA 4.0)
tags: [product-discovery, opportunity-solution-tree, outcome-driven, product-manager, problem-framing, solution-comparison]
related: [build-continuous-discovery-habit, run-assumption-mapping, write-problem-statement, apply-jobs-to-be-done, design-experiment, design-now-next-later-roadmap]
---

# Apply the Opportunity Solution Tree

Map one measurable outcome to the customer opportunities (needs, pains, desires) that could move it, then to several candidate solutions per opportunity and the assumption tests for each, so the team chooses what to build by comparing options instead of defending the first idea.

## Why This Is Best Practice

**Adopted by:** Teresa Torres's opportunity solution tree is the core visual of *Continuous Discovery Habits* and is taught in product-discovery programs and used by product teams across SaaS companies; it operationalizes the outcome-over-output principle in Marty Cagan's *Inspired* and *Empowered*.
**Impact:** Making the outcome explicit stops feature requests from going straight to the roadmap; framing work as opportunities exposes the many-to-one relationship between solutions and needs, so teams compare options and test assumptions before committing engineering time.
**Why best:** Feature lists and backlogs show what to build but not why; the tree keeps the "why" (outcome), the "for whom" (opportunity), and the "how" (solution) visibly linked, and forces "compare and contrast" decisions instead of "whether or not" decisions about a single idea.

Sources: Torres, *Continuous Discovery Habits* (Product Talk, 2021); Cagan, *Inspired* 2nd ed. (2017); Heath & Heath, *Decisive* (2013) on widening options

## Steps

### 1. Set one measurable outcome at the root

Translate the request into the change it is supposed to cause. "We need a mobile app" → "increase weekly active field users from X to Y". Prefer a product outcome the team can influence (behavior in the product) over a lagging business outcome (revenue). One tree, one outcome.

### 2. Map opportunities from customer evidence

Opportunities are unmet needs, pain points, or desires stated from the customer's point of view ("I can't log a visit while I'm offline"), not features. Source them from interviews, support tickets, and observed behavior. Group them into parent and child opportunities until the children are small enough to solve one at a time.

### 3. Choose a target opportunity

Compare sibling opportunities on size (how many customers, how often), alignment with the outcome, and strategic fit. Pick one; leave the others on the tree for later.

### 4. Generate at least three solutions for it

Brainstorm several distinct solutions for the target opportunity — including the one the stakeholder asked for. Three or more forces comparison and prevents anchoring on the first idea.

### 5. Identify the riskiest assumptions per solution

For each candidate, list what must be true across desirability, usability, feasibility, and viability (`run-assumption-mapping`). Mark the leap-of-faith assumptions.

### 6. Design small assumption tests

Attach a cheap test to each leap-of-faith assumption — a prototype test, a one-question survey, a data pull, a fake door. Run tests across solutions in parallel so evidence decides, not opinion.

### 7. Pick a starting solution and revisit the tree weekly

Choose the solution whose critical assumptions survived testing. Update the tree as new interviews add opportunities or tests kill solutions; it is a living artifact, not a one-off diagram.

## Rules

- Exactly one outcome per tree, and it must be measurable.
- Opportunities are phrased as customer problems, never as features.
- Never evaluate a single solution in isolation — compare at least three.
- Every opportunity should trace to real customer evidence; mark assumptions as assumptions.
- Test assumptions, not whole solutions, wherever possible.
- Keep the stakeholder's original request on the tree as one candidate — that is how you bring them along.

## Examples

**"Sales says we need a mobile app."** Outcome set to "raise weekly visit logs per field rep". Interviews surface opportunities: "I forget details by the time I'm at a desk", "I have no signal on site". Target: forgetting details. Solutions: native app, SMS-to-log, voice note that auto-transcribes. A one-week concierge test of voice notes showed reps used it daily; the team built that first and parked the full app.

**B2B onboarding drop-off.** Outcome: percentage of new accounts inviting a teammate in week one. Opportunity "I don't know who on my team should be invited" beat "setup takes too long" on evidence; three solutions were tested with prototypes before any build.

## Common Mistakes

- **Outcome is an output** ("ship the app") — then every tree has one obvious branch.
- **Opportunities written as solutions** ("need better search") — rewrite as the customer's struggle.
- **One solution per opportunity** — the tree becomes a feature list with extra boxes.
- **Building the tree from internal opinion** with no interviews behind the opportunities.
- **Drawing it once** for a planning deck and never updating it.

## When NOT to Use

- The problem and solution are already well understood and low risk (a bug, a compliance change) — just deliver it.
- You need to sharpen the problem itself before mapping options — use `write-problem-statement` or `apply-problem-reframing`.
- Testing a single known hypothesis statistically — use `design-experiment`.
