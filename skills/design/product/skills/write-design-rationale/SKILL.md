---
name: write-design-rationale
description: Use when a design decision will be questioned later — a departure from an established pattern, a contested direction, a trade-off that drops something stakeholders wanted — or when teams keep relitigating past design choices because nobody recorded why they were made.
source: Allan MacLean, Richard Young, Victoria Bellotti & Thomas Moran, "Questions, Options, and Criteria — Elements of Design Space Analysis" (Human-Computer Interaction, 1991); Michael Nygard, "Documenting Architecture Decisions" (2011); Tom Greever, "Articulating Design Decisions" (O'Reilly, 2nd ed. 2020); owl-listener/designer-skills design-rationale (MIT)
tags: [design-rationale, decision-record, design-documentation, trade-offs, designer, stakeholder-communication]
related: [write-adr, negotiate-design-scope, run-design-critique, write-design-principles]
---

# Write Design Rationale

Record a design decision as question, options, criteria, evidence, choice, and trade-offs, written at the time of the decision and stored next to the design, so it can be understood and revisited months later.

## Why This Is Best Practice

**Adopted by:** Design-rationale research (QOC design space analysis) has a long HCI history; architecture decision records (Nygard) are now standard in software teams and the same structure carries over to design; Greever's method for articulating design decisions is widely taught to product designers.
**Impact:** Recorded rationale stops repeat debates, speeds onboarding, and makes it clear when the original assumptions no longer hold — so decisions get revisited for the right reasons.
**Why best:** Rationale reconstructed after the fact turns into post-hoc justification. Writing options and criteria at decision time preserves what was actually known and what was traded away.

Sources: MacLean et al. (1991); Nygard (2011); Greever, *Articulating Design Decisions* (2020)

## Steps

### 1. Decide whether it needs a record

Write one for: major direction choices, departures from the design system or conventions, decisions with known costs, decisions a stakeholder disagreed with. Skip routine pattern reuse.

### 2. State the question

The design question being answered, phrased neutrally: "How should users switch between workspaces?" — not "Why the sidebar is better."

### 3. List the options considered

Two to four real alternatives with a one-line description and a sketch or link. Include the one you rejected that someone senior liked.

### 4. Name the criteria

What the options were judged against: user needs from research, design principles, business goal, accessibility, technical cost, consistency. Rank criteria if they conflict.

### 5. Attach evidence

Research findings, test results, analytics, standards (WCAG criterion numbers), platform guidelines. Mark what is evidence and what is judgment.

### 6. Record the decision and trade-offs

The chosen option, why it best meets the ranked criteria, what it sacrifices, who decided, and the date.

### 7. Set the revisit trigger

How you will know it was right (metric, test, feedback signal) and what would reopen it ("if workspace count per user exceeds N").

### 8. Store it with the work

Link from the design file, the spec, and the ticket. Mark superseded records rather than deleting them.

## Rules

- Write during the decision, not after.
- Always list rejected options and why.
- Separate evidence from opinion.
- Name the decider and the date.
- Include a validation signal and a revisit trigger.
- Keep it to one page.

## Examples

**Navigation:** Question: workspace switching. Options: sidebar list, top-bar dropdown, command palette only. Criteria: research showed most users have 1–3 workspaces (frequency of switching low), mobile parity, discoverability. Decision: top-bar dropdown; trade-off: power users with many workspaces get slower switching — mitigated by palette shortcut. Revisit if many-workspace users become a significant share.

**Override recorded:** Leadership chose a red "Buy" button against the brand palette; the record captured the goal (urgency), the alternatives offered, and a planned A/B check.

## Common Mistakes

- **Only the winning option** documented — looks like justification, not reasoning.
- **Preference as rationale** ("it's cleaner").
- **Writing it months later** from memory.
- **Storing it somewhere nobody looks** — the debate repeats.
- **No revisit trigger** — decisions become dogma.

## When NOT to Use

- Recording a software architecture decision — use `write-adr`.
- Persuading a stakeholder live — use `negotiate-design-scope`; the record supports that conversation.
- Trivial or reversible choices that no one will question.
