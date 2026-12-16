---
name: plan-stakeholder-engagement
description: Use when starting a project, product launch, or cross-functional initiative and people keep getting surprised — an executive blocks late, a dependent team learns about changes from release notes, or everyone gets the same status email — and you need to identify stakeholders, map their power and interest, and plan how and how often to engage each.
source: PMI, "PMBOK Guide" (7th ed., 2021) — stakeholder performance domain, and (6th ed., 2017) — Identify Stakeholders, Plan Stakeholder Engagement, stakeholder engagement assessment matrix; Aubrey Mendelow, "Environmental Scanning — The Impact of the Stakeholder Concept" (ICIS, 1991) — power/interest grid; ISO 21502 (2020) — project management guidance; Axelos, "PRINCE2" (2017) — communication management approach; phuryn/pm-skills stakeholder-map (MIT)
tags: [stakeholder-management, power-interest-grid, communication-plan, project-management, cross-functional-alignment, change-management]
related: [apply-power-mapping, design-stakeholder-coalition, design-raci-matrix, design-risk-register, write-progress-plans-problems-update]
---

# Plan Stakeholder Engagement

List everyone who affects or is affected by the work, place each on a power/interest grid, record their current versus needed engagement, and set a per-group engagement plan (purpose, channel, frequency, owner, message) that you review as the project changes.

## Why This Is Best Practice

**Adopted by:** Stakeholder identification and engagement planning are core PMI PMBOK processes and a performance domain in the 7th edition; PRINCE2 requires a communication management approach; ISO 21502 includes stakeholder engagement in project guidance; Mendelow's power/interest grid is the most widely taught mapping tool.
**Impact:** Late surprises from powerful but uninformed stakeholders are a common cause of rework and cancellation; tailored engagement focuses scarce leadership time on the few who decide while keeping everyone else informed.
**Why best:** One-size status broadcasts overload the uninvolved and under-involve decision-makers; ad hoc engagement depends on who happens to ask. An explicit map and plan makes engagement deliberate, assignable, and reviewable.

Sources: PMI, *PMBOK Guide* 6th (2017) and 7th (2021) eds.; Mendelow (1991); ISO 21502:2020; Axelos, *PRINCE2* (2017)

## Steps

### 1. Identify stakeholders broadly

Brainstorm by category: sponsors and executives, teams doing the work, dependent/upstream teams, functions (legal, security, finance, support, sales, marketing), end users, customers, partners, regulators. Ask each identified stakeholder "who else should know?"

### 2. Record what each cares about

For each: role, what they gain or lose, likely concerns, what they control (budget, approval, people, a dependency).

### 3. Place them on the power/interest grid

| | High interest | Low interest |
|---|---|---|
| **High power** | Manage closely — involve in decisions, frequent 1:1 | Keep satisfied — concise periodic updates, consult on their concerns |
| **Low power** | Keep informed — regular updates, demos, invite feedback | Monitor — light-touch, available on request |

Use the formal org chart only as a start; real influence can differ (see `apply-power-mapping`).

### 4. Assess current vs. desired engagement

Use the PMBOK engagement levels: unaware, resistant, neutral, supportive, leading. Mark current (C) and desired (D) for each key stakeholder. Gaps drive actions.

### 5. Write the engagement plan

| Stakeholder | Quadrant | C → D | Purpose | Channel | Frequency | Owner | Key message |
|---|---|---|---|---|---|---|---|

Match channel to need: decisions in meetings, status in async written updates, broad audiences in demos or Q&A.

### 6. Flag conflicts

Note stakeholders with competing interests (e.g., security wants delay, sales wants speed). Plan how to surface the trade-off to the decision-maker early rather than mediating privately.

### 7. Review and update

Revisit at each phase gate or major change; stakeholders move quadrants (a low-interest finance lead becomes high-interest when budgets are cut).

## Rules

- Identify before you communicate; ask who's missing.
- Tailor engagement by power and interest — not one broadcast for all.
- Every engagement line has an owner and frequency.
- Track the gap between current and desired engagement.
- Treat the map as sensitive; share the plan, not candid assessments of people.

## Examples

**Billing migration:** Map shows the CFO (high power, low interest) and support lead (low power, high interest) were both missing from the status list. Plan: CFO gets a monthly 5-line summary focused on revenue risk; support gets biweekly demos and early access to the new admin screens. The support lead moves from resistant to supportive before cutover.

**Conflict flagged:** Legal (high power) wants a 4-week review; marketing wants launch at a conference in 3 weeks. Both are put in front of the sponsor in week 1 with options, instead of discovered in week 3.

## Common Mistakes

- **Mapping only internal stakeholders** — forgetting users, partners, regulators.
- **Same update for everyone.**
- **Static map** created at kickoff and never revisited.
- **Confusing title with power.**
- **No owner** for engaging each stakeholder.

## When NOT to Use

- Building a coalition for an organizational change with active resistance — use `design-stakeholder-coalition`.
- Clarifying who decides vs. who is consulted on tasks — use `design-raci-matrix`.
- Tiny, single-team work with no external dependencies.
