---
name: design-now-next-later-roadmap
description: Use when a product roadmap is a dated list of features that keeps slipping, stakeholders treat every roadmap item as a promise, the team cannot explain how roadmap items connect to business goals, or leadership asks for a roadmap that shows strategy and learning rather than a release calendar.
source: Janna Bastow, "Now-Next-Later Roadmap" (ProdPad, 2014); C. Todd Lombardo, Bruce McCarthy et al., "Product Roadmaps Relaunched" (O'Reilly, 2017); Ryan Singer, "Shape Up" (Basecamp, 2019); Marty Cagan, "Inspired" 2nd ed. (2017); deanpeters/Product-Manager-Skills now-next-later-roadmap, roadmap-planning (CC BY-NC-SA 4.0)
tags: [product-roadmap, now-next-later, outcome-based-roadmap, product-manager, stakeholder-alignment, strategy-execution]
related: [apply-opportunity-solution-tree, design-user-story-map, write-epic-hypothesis, apply-prioritization-framework, write-okrs, design-north-star-metric]
---

# Design a Now-Next-Later Roadmap

Build a two-layer roadmap: a strategic Now / Next / Later view of product outcomes that ladder up to a business outcome, and beneath it a tactical release plan of epics for the Now column only — with horizons expressing confidence, not dates.

## Why This Is Best Practice

**Adopted by:** The Now-Next-Later format (Janna Bastow, ProdPad) and outcome-based roadmaps (*Product Roadmaps Relaunched*) are widely used by product organizations; Marty Cagan and SVPG argue for outcome-based roadmaps over feature timelines, and the format is native in tools such as ProdPad, Productboard, and Aha!.
**Impact:** Removing false date precision from uncertain work reduces broken commitments and the rework of constantly re-dating roadmaps, while explicit outcomes let stakeholders judge whether the plan serves the strategy.
**Why best:** Timeline roadmaps imply certainty the team does not have and lock in solutions before discovery; Now-Next-Later communicates intent and sequence while leaving room to change solutions as evidence arrives.

Sources: Bastow, ProdPad Now-Next-Later; Lombardo, McCarthy, Ryan & Connors, *Product Roadmaps Relaunched* (2017); Cagan, *Inspired* (2017); Singer, *Shape Up* (2019)

## Steps

### 1. Name the business outcome

Start with the one or two business outcomes the roadmap serves (from strategy or OKRs) — e.g., "grow net revenue retention in mid-market". Everything below must ladder up to it.

### 2. List product outcomes

Write the customer behavior changes that would drive the business outcome ("admins configure integrations without support"). For each, add one line explaining how it moves the business outcome. Items that cannot ladder up do not go on the roadmap.

### 3. Place each by confidence

- **Now** — validated problem, solution reasonably understood, team working on it.
- **Next** — problem validated, solution still open; discovery under way.
- **Later** — strategically important, problem not yet validated.

Horizons are confidence levels, not calendar quarters. Items move left as evidence grows.

### 4. Attach discovery to Next and Later

For each Next/Later item, name the cheapest learning activity that would move it left (interviews, prototype test, data pull). That is the roadmap's discovery work.

### 5. Build the tactical release plan for Now only

Break Now outcomes into epics with hypotheses (`write-epic-hypothesis`), time-boxed in fixed cycles (fixed time, variable scope). Commit outcome epics to roughly half to two-thirds of capacity; reserve the rest for maintenance, bugs, and unplanned work.

### 6. Review on a fixed cadence

Revisit monthly or each cycle: move items left or drop them, record why, and share changes with stakeholders as learning, not slippage.

## Rules

- Every item ladders up to a named business outcome — no orphans.
- Roadmap items are outcomes or problems, not features, except in the Now release plan.
- No dates on Next or Later.
- Capacity is never 100% committed to planned outcome work.
- Dropping a Later item after evidence is success, not failure — say so.
- Keep it to one page; detail lives in epics and discovery notes.

## Examples

**Mid-market SaaS.** Business outcome: improve net revenue retention. Now: "admins set up SSO without support" (epics planned in 6-week cycles). Next: "teams discover advanced reports" (prototype testing). Later: "finance can forecast usage" (three interviews scheduled). The CRO stopped asking for dates on Later items once each showed its validation step.

**Feature-request backlog.** A sales-driven list of 40 features was grouped into five customer problems; three had no link to the year's outcome and were removed from the roadmap with an explanation to requesters.

## Common Mistakes

- **Relabelling a feature timeline** as Now/Next/Later while still promising dates.
- **Outputs as outcomes** ("launch reporting v2").
- **Full capacity commitment**, leaving no room for the unplanned.
- **Static roadmap** that is not reviewed as evidence changes.
- **No discovery attached** to Next and Later, so nothing ever moves left.

## When NOT to Use

- Contractual or regulatory deliveries with fixed dates — a dated plan is required.
- Choosing which items rank above others — use `apply-prioritization-framework`.
- Setting the company-level goals themselves — use `write-okrs`.
