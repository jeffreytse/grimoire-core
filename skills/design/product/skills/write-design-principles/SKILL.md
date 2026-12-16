---
name: write-design-principles
description: Use when a product or design team keeps re-arguing the same trade-offs (simple vs powerful, guided vs flexible), when existing principles are platitudes like "simple" or "delightful" that no one can disagree with, or when a growing team needs shared criteria to make consistent decisions without escalating to a lead.
source: UK Government Digital Service, "Government Design Principles" (2012); Dieter Rams, "Ten Principles for Good Design" (c. 1980); Jared Spool, "Creating Great Design Principles — 6 Counter-intuitive Tests" (UIE, 2016); owl-listener/designer-skills design-principles (MIT)
tags: [design-principles, decision-making, team-alignment, product-strategy, designer, design-leadership]
related: [write-product-vision, write-design-rationale, run-design-critique, build-design-review-gates]
---

# Write Design Principles

Write a short, ranked set of opinionated principles — each with a statement, rationale, and an example of what it rules out — that resolve the trade-offs your team actually argues about.

## Why This Is Best Practice

**Adopted by:** GOV.UK's design principles guide hundreds of government services; Rams' principles shaped industrial and digital design for decades; product teams at many companies publish principles to scale decision-making.
**Impact:** Good principles let individuals make consistent calls without a lead in the room and shorten critique and review debates to "which principle applies?".
**Why best:** Generic values ("simple", "intuitive") fail Spool's test — nobody would argue for the opposite, so they decide nothing. Principles that take a stance and are ranked for conflicts are usable as criteria.

Sources: GDS, Government Design Principles (2012); Rams (c. 1980); Spool, UIE (2016)

## Steps

### 1. Collect the recurring arguments

Gather the last 10–20 contested decisions from critiques, reviews, and tickets. Each argument is a trade-off a principle should settle.

### 2. Gather inputs

Product vision and strategy, research insights about users, brand values, constraints (regulation, platform). Principles must be grounded in these, not invented in a workshop.

### 3. Draft candidates as stances

Workshop with design, product, and engineering. Phrase each as a choice between two goods: "Clarity over density", "Do the hard work to make it simple" (GDS). Test: would a reasonable team choose the opposite? If not, it is a platitude — rewrite or drop.

### 4. Write each principle fully

- **Title** — 2–6 words, memorable
- **Statement** — one or two sentences
- **Rationale** — why, linked to users or strategy
- **Applies when / example** — a real decision it settled
- **Counter-example** — what it rules out

### 5. Rank them

Order principles for conflicts: when two collide, the higher one wins. Keep the set to roughly 3–7.

### 6. Test against past decisions

Apply them to the collected arguments. If they don't resolve most of them, revise. If they would have produced decisions you now regret, revise.

### 7. Embed them

Reference principles in critique, review gates, and design rationale records. Revisit annually or when strategy changes.

## Rules

- A principle someone could reasonably oppose is a real principle; one nobody would oppose is a platitude.
- Every principle has an example and a counter-example.
- Rank them for conflicts.
- Keep the set small enough to remember.
- Principles are cited in reviews, or they are wallpaper.

## Examples

**B2B analytics tool:**
1. *Answers before exploration* — default views answer the top three questions; exploration is one click away. Rules out empty, build-your-own dashboards as the landing state.
2. *Show the data's limits* — sample sizes and freshness are always visible. Rules out rounded hero numbers without context.
Ranked 2 above 1 when a clean headline would hide a data caveat.

**Platitude rewritten:** "Simple" → "Fewer choices, smarter defaults — we'd rather remove a setting than explain it."

## Common Mistakes

- **Platitudes** ("intuitive", "beautiful") that decide nothing.
- **Too many** — 15 principles nobody remembers.
- **No ranking** — conflicts go unresolved.
- **Written by one person** without the team who must use them.
- **Never referenced** after the launch poster.

## When NOT to Use

- Defining long-term product direction — use `write-product-vision`.
- A brand voice or visual language — use brand guidelines.
- Recording a single decision — use `write-design-rationale`.
