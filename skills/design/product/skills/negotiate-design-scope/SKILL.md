---
name: negotiate-design-scope
description: Use when design quality is under pressure from a compressed timeline, a scope cut made without design input, a stakeholder overriding a design decision ("make the button red"), engineering building ahead of design, or a resourcing request — and the designer needs to reach an informed trade-off rather than either caving or digging in.
source: Roger Fisher & William Ury, "Getting to Yes — Negotiating Agreement Without Giving In" (1981; 3rd ed. 2011); Tom Greever, "Articulating Design Decisions" (O'Reilly, 2nd ed. 2020); Kim Goodwin, "Designing for the Digital Age" (2009); owl-listener/designer-skills design-negotiation (MIT)
tags: [design-advocacy, negotiation, scope-trade-offs, stakeholder-management, designer, principled-negotiation]
related: [write-design-rationale, apply-tactical-empathy-negotiation, negotiate-business-deal, audit-design-debt, design-decision-rights-framework]
---

# Negotiate Design Scope

Turn a design-quality dispute into an explicit trade-off conversation — interests behind each position, evidence of user risk, concrete options with costs — and record the agreed outcome, including any debt accepted.

## Why This Is Best Practice

**Adopted by:** Principled negotiation (*Getting to Yes*) is the standard method taught in business and law schools; Greever's approach applies it to design reviews and is widely used by product designers working with executives.
**Impact:** Designers who frame trade-offs in business and user-risk terms keep influence over outcomes; those who argue taste lose the room and get routed around.
**Why best:** Positional bargaining ("we need four weeks" vs "two") ends in a split nobody planned. Separating interests from positions and offering options exposes solutions both sides can accept, and documenting accepted risk keeps it visible.

Sources: Fisher & Ury, *Getting to Yes* (2011); Greever, *Articulating Design Decisions* (2020); Goodwin, *Designing for the Digital Age* (2009)

## Steps

### 1. Find the interest behind the position

Ask what outcome the request serves. "Make it red" → urgency on the CTA. "Ship in two weeks" → a sales commitment or a competitor launch. Write down both sides' interests.

### 2. Define "done" together

Separate shipped, right, and defensible. Agree which user outcomes are non-negotiable (task completion, accessibility, legal compliance) and which are polish.

### 3. Bring evidence, not preference

Usability test results, funnel data, WCAG criteria, platform conventions, support-ticket volume, precedent in the design system. Quantify the user risk of the cut ("6 of 8 participants failed to find the export without the step we'd remove").

### 4. Offer options with explicit costs

Never a single counter-position. For example:
- **A** — full scope, ships in four weeks.
- **B** — core flow in two weeks; empty and error states use system defaults; polish follows next sprint.
- **C** — ship in two weeks behind a flag to a subset of users while the rest is finished.
Each option lists what users lose and what risk the business accepts.

### 5. Separate the request from the solution

For stakeholder overrides, validate the goal and offer several ways to reach it — including theirs — with trade-offs ("three ways to create urgency; red also collides with our error color").

### 6. Agree and record

Who decided, what was chosen, what debt or risk was accepted, when it will be revisited. Add accepted design debt to the debt register with an owner.

### 7. Fix the process for next time

If the conflict came from design being excluded upstream, agree on a process change (design input at kickoff, a review gate) separately from the immediate decision.

## Rules

- Argue interests and user outcomes, not taste.
- Always present at least two options with costs.
- Hold firm only on non-negotiables you named upfront (accessibility, legal, core task success).
- Don't relitigate what is already built — influence what can still change.
- Write down the decision and the accepted debt.

## Examples

**Timeline compression:** PM needs launch before a conference. Designer offers option B with a written list of deferred states and a follow-up ticket; PM accepts, debt logged with a date.

**Executive override:** CEO wants a pop-up promo on every page load. Designer acknowledges the goal (promo awareness), shows bounce data from a prior interstitial, proposes a persistent banner plus a one-time modal for returning users, and runs the comparison as an experiment.

## Common Mistakes

- **Arguing aesthetics** to non-designers.
- **All-or-nothing stance** that forces a win/lose decision.
- **Caving silently** and leaving the risk undocumented.
- **Relitigating shipped work** instead of shaping the next change.
- **Escalating before** exploring interests with the other party.

## When NOT to Use

- Commercial deal or contract negotiation — use `negotiate-business-deal`.
- Documenting a settled decision for posterity — use `write-design-rationale`.
- Unclear decision ownership is the root problem — use `design-decision-rights-framework` first.
