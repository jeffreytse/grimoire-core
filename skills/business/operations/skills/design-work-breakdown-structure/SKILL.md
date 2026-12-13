---
name: design-work-breakdown-structure
description: Use when a project or goal feels too big and vague to estimate, assign, or start — a product launch, an event, a thesis, a move, a migration — and you need to break it into independent deliverable modules small enough to own, estimate, and finish one at a time.
source: Project Management Institute, "Practice Standard for Work Breakdown Structures" (3rd ed., 2019) and PMBOK Guide; US Department of Defense, MIL-STD-881 (1968–present); David Allen, "Getting Things Done" (2001) — next actions
tags: [work-breakdown-structure, decomposition, project-planning, task-breakdown, estimation, modular-work]
related: [plan-project-schedule, apply-backward-planning, design-issue-tree, plan-vertical-slice-tasks, apply-minimum-viable-start]
---

# Design Work Breakdown Structure

Decompose the whole result into deliverables, then sub-deliverables, until each piece is a self-contained work package one owner can finish in days — so the big task becomes a set of manageable, trackable modules.

## Why This Is Best Practice

**Adopted by:** The WBS is a core artifact in PMI's PMBOK and required by US defense acquisition (MIL-STD-881). It is used in construction, engineering, events, and software projects worldwide. Allen's GTD applies the same decomposition to personal projects through "next actions."
**Impact:** PMI identifies the WBS as the foundation for scope, cost, schedule, and responsibility planning; work not in the WBS is out of scope. Decomposition improves estimate accuracy because small tasks are easier to estimate than large ones, and reduces the overwhelm that drives procrastination.
**Why best:** The alternatives — a flat to-do list, or planning only the next step — miss deliverables and hide dependencies. A deliverable-oriented hierarchy covers 100% of the scope and makes progress measurable.

Sources: PMI, *Practice Standard for Work Breakdown Structures* (2019); PMI, *PMBOK Guide*; MIL-STD-881F (2022); Allen, *Getting Things Done* (2001)

## Steps

### 1. Define the final deliverable

What exists when the project is done? "A company offsite for 80 people on 12 May."

### 2. Break it into major deliverables

Split by outcome, not activity: venue, travel, agenda, catering, communications. Each level must add up to 100% of the parent — nothing missing, nothing extra.

### 3. Decompose until work packages are manageable

Stop when a piece is:
- owned by one person,
- doable in roughly 1–10 days (the 8/80-hour guideline),
- clear about when it's done.

### 4. Make modules independent where possible

Minimize dependencies between packages; note the ones that remain.

### 5. Estimate and assign each package

Estimate effort per package and roll up. Assign an owner to each.

### 6. Use the WBS to schedule and track

Sequence packages (`plan-project-schedule`), track completion per package, and update the WBS when scope changes.

## Rules

- Decompose by deliverables, not activities.
- Children add up to 100% of the parent.
- Each work package has one owner and a clear done state.
- Keep packages small enough to finish in days.
- Change scope by changing the WBS explicitly.

## Examples

**Offsite planning:**
```
1 Offsite
  1.1 Venue — shortlist, contract, layout
  1.2 Travel — booking policy, flights, transfers
  1.3 Agenda — sessions, speakers, materials
  1.4 Catering — menu, dietary needs
  1.5 Communications — invite, reminders, FAQ
```
Each sub-item has an owner and estimate. The team sees catering can't start until the venue is signed.

**Thesis:** Chapters → sections → "draft section 2.3 (3 days)." The writer works through one package at a time instead of facing "write thesis."

## Common Mistakes

- **Activity lists:** "meetings," "research" without deliverables.
- **Missing scope:** children don't cover the parent.
- **Packages too big:** "build the backend."
- **Too detailed:** micromanaging hour-level tasks.
- **Shared ownership:** no one accountable.

## When NOT to Use

- Small tasks with obvious steps.
- Highly uncertain exploratory work — use iterations.
- Breaking down a problem's causes — use `design-issue-tree`.
