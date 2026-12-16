---
name: apply-lean-ux-canvas
description: Use when a team is handed a feature request or initiative and is about to start designing or building without a shared statement of the business problem, the outcome that would count as success, who it is for, and which assumption to test first — or when a kickoff keeps sliding into solution debates.
source: Jeff Gothelf & Josh Seiden, "Lean UX" (3rd ed., O'Reilly, 2021) — Lean UX Canvas v2; Gothelf, "The Lean UX Canvas" (jeffgothelf.com, 2016/2019); Josh Seiden, "Outcomes Over Output" (2019); Eric Ries, "The Lean Startup" (2011); deanpeters/Product-Manager-Skills lean-ux-canvas (CC BY-NC-SA 4.0)
tags: [lean-ux, hypothesis-driven-design, problem-framing, product-team, outcome-focus, assumption-testing, kickoff]
related: [write-problem-statement, run-assumption-mapping, apply-opportunity-solution-tree, write-proto-persona, apply-lean-startup-methodology, design-experiment]
---

# Apply the Lean UX Canvas

Fill the eight boxes of Gothelf's Lean UX Canvas in order so a team agrees on the business problem, the measurable outcome, the users, and the single riskiest hypothesis — and names the smallest experiment to test it — before anyone commits to building.

## Why This Is Best Practice

**Adopted by:** The Lean UX Canvas is the central tool of *Lean UX* (Gothelf & Seiden), a standard text in product and UX programs; it is widely used by agile product teams and taught in product management curricula alongside Lean Startup and outcome-based roadmapping.
**Impact:** Moves the team's unit of work from "ship feature X" to "change behavior Y," which makes it possible to stop or pivot on evidence rather than sunk cost. It surfaces disagreement about the problem at kickoff, when it is cheapest to resolve.
**Why best:** A PRD or feature brief starts from a solution; the canvas starts from a problem and an outcome and treats every solution as a hypothesis. Unlike a business model canvas, it is scoped to one initiative and ends in a concrete next experiment, not a description.

Sources: Gothelf & Seiden, *Lean UX* (2021); Seiden, *Outcomes Over Output* (2019); Ries, *The Lean Startup* (2011)

## Steps

### 1. Box 1 — Business problem

Write what changed in the world (market, customers, competitors, internal metrics) that created a problem worth solving, and what is at stake if nothing changes. No features in this box. If the request arrived as a solution ("build a dashboard"), ask "what is that supposed to fix?" until you reach a problem.

### 2. Box 2 — Business outcomes

State measurable **behavior changes** that would show the problem is being solved — leading indicators (e.g. "trial users invite a teammate in week 1") rather than only lagging ones (revenue). Outcomes describe what people do differently, not what the team ships.

### 3. Box 3 — Users

Name the one or two personas to focus on first. If no validated persona exists, use a proto-persona and mark it as an assumption (`write-proto-persona`).

### 4. Box 4 — User outcomes and benefits

Why would these users seek this out? What goal do they reach, what pain goes away, how do they want to feel? Write it from their side, not the company's.

### 5. Box 5 — Solutions

Brainstorm several candidate features, services, or policy changes that could deliver both the business and user outcomes. Keep more than one; the canvas is about choosing what to test, not committing.

### 6. Box 6 — Hypotheses

Combine boxes 2–5 into testable statements:

> We believe that we will achieve **[business outcome]** if **[user]** attains **[benefit]** with **[solution]**.

Write one hypothesis per solution–user pair.

### 7. Box 7 — What is most important to learn first

For each hypothesis, ask which assumption, if wrong, makes the whole idea fail. Pick the single riskiest one (usually value or desirability before feasibility). Use `run-assumption-mapping` if the team cannot agree.

### 8. Box 8 — Least work to learn next

Design the smallest experiment that produces evidence on box 7: interviews, a fake door, a concierge test, a clickable prototype, a data pull. Define what result would confirm or kill the hypothesis **before** running it.

### 9. Run, then revisit the canvas

After the experiment, update boxes 6–8. The canvas is a living document reviewed each learning cycle, not a kickoff artifact filed away.

## Rules

- Fill boxes in order — skipping to box 5 is the failure the canvas exists to prevent.
- Business outcomes are behavior changes with a metric, not outputs or launches.
- Every solution is written as a hypothesis, never as a commitment.
- Box 7 holds exactly one assumption at a time.
- Box 8 names a pass/fail threshold before the experiment starts.

## Examples

**B2B onboarding request:** Sales asks for "a setup wizard." Box 1 reframes it: new accounts stall before connecting data, and stalled accounts rarely convert. Box 2: "% of trials that connect a data source within 3 days." Box 6 hypothesis pairs admins with a guided import. Box 7: "admins have the credentials on hand." Box 8: five concierge onboarding calls — if most admins lack credentials, the wizard is the wrong fix.

**Consumer feature idea:** A team wants social sharing. Box 4 reveals users want reassurance their plan is reasonable, not audience. The hypothesis shifts to an expert-review feature, tested with a fake-door button before any build.

## Common Mistakes

- **Problem box that is a solution in disguise** — "we lack a mobile app."
- **Vanity outcomes** — page views or "launch by Q3" instead of behavior change.
- **One solution only**, which turns the canvas into a feature spec.
- **Testing the easiest assumption** instead of the riskiest.
- **Experiments without a decision threshold**, so every result reads as success.

## When NOT to Use

- The problem and solution are already validated and the work is pure delivery — go to `write-prd`.
- Small, reversible fixes where building is cheaper than testing.
- Company-level strategy or business model design — use a business model canvas instead.
