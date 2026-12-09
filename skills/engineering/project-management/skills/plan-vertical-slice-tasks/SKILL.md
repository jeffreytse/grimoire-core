---
name: plan-vertical-slice-tasks
description: Use when breaking a spec, plan, or feature into tasks or tickets — for a team or for AI coding agents — and the breakdown is by layer (all the schema, then all the API, then all the UI) or into tasks too big to verify, so nothing works end-to-end until the very end.
source: Andrew Hunt & David Thomas, "The Pragmatic Programmer" (1999; 20th anniversary ed. 2019) — tracer bullets; Bill Wake, "INVEST in Good Stories" (2003); Matt Pocock skills (to-tickets) and Addy Osmani agent-skills (planning-and-task-breakdown), MIT
tags: [task-breakdown, vertical-slicing, tracer-bullets, ticket-planning, ai-agent-tasks, incremental-delivery]
related: [apply-small-batch-delivery, apply-vertical-slice-architecture, write-tech-spec, plan-sprint, plan-project-schedule, apply-test-driven-development]
---

# Plan Vertical Slice Tasks

Break work into thin, end-to-end slices — each cutting through every layer, independently verifiable, small enough for one focused session — and order them by explicit blocking dependencies.

## Why This Is Best Practice

**Adopted by:** Hunt and Thomas's "tracer bullets" (The Pragmatic Programmer) and vertical user-story slicing (INVEST, Bill Wake) are standard in agile teams; Scrum and XP practice slices stories to deliver working increments. Agent-workflow guides (Addy Osmani's agent-skills, Matt Pocock's to-tickets) apply the same rule to AI coding agents: each task sized to one fresh context window and ending in a verifiable state.
**Impact:** Vertical slices surface integration problems in the first slice rather than at the end, and each finished slice is demoable, so progress is real and feedback arrives early. For AI agents, tasks that fit one context window and end with a passing check avoid the quality drop of long, sprawling sessions.
**Why best:** Horizontal (layer-by-layer) breakdowns defer all integration risk to the end and produce nothing usable until every layer is done. Thin vertical slices with explicit dependencies let work proceed in parallel where possible and stop safely at any point.

Sources: Hunt & Thomas, "The Pragmatic Programmer" (2019), "Tracer Bullets"; Wake, "INVEST in Good Stories, and SMART Tasks" (xp123.com, 2003); mattpocock/skills `to-tickets`; addyosmani/agent-skills `planning-and-task-breakdown`

## Steps

### 1. Gather the source of truth

Start from the spec, PRD or agreed plan (`write-tech-spec`). List the user-visible behaviors it requires and the acceptance criteria for each.

### 2. Do prefactoring first

If existing code must be reshaped before new behavior fits cleanly, make that its own first task(s), behavior-neutral and verified by existing tests.

### 3. Draft vertical slices

Each slice:
- Cuts a narrow but complete path through every layer (data, API, UI, tests).
- Delivers one end-to-end behavior that can be demonstrated or verified alone.
- Fits one focused session — for an agent, one fresh context window.
- Starts with a walking skeleton: the thinnest path that works end-to-end, then widened by later slices.

Exception: a wide mechanical refactor (rename a column, retype a shared symbol) is one task across all call sites.

### 4. Write each task

| Field | Content |
|-------|---------|
| Title | Short, behavior-focused |
| What it delivers | The end-to-end behavior from the user's view |
| Acceptance criteria | Checks that prove it works (tests, demo steps) |
| Blocked by | Only tasks that genuinely gate it |

### 5. Check the breakdown

INVEST: independent, negotiable, valuable, estimable, small, testable. Is each task's dependency real? Should any be merged or split? Would a reviewer know when each is done?

### 6. Publish in dependency order

Create tickets blockers-first so later tickets can reference earlier ones; for agents, write one file per task.

## Rules

- Slice vertically through all layers; avoid layer-only tasks.
- Every task ends in a verifiable state with clear acceptance criteria.
- Size each task to one focused session or context window.
- Do prefactoring before feature slices.
- Declare only real blocking dependencies.
- Wide mechanical refactors are one task, not slices.

## Examples

**"Users can export reports as CSV":** Task 1 (walking skeleton): export button → API endpoint → returns a CSV of one hard-coded column → test verifies download. Task 2: all report columns with correct formatting. Task 3: date-range filter applied to export. Task 4: exports over 10k rows run as background jobs with an email link. Each task is demoable; task 4 is blocked by task 2 only.

## Common Mistakes

- **Layer tasks:** "build the database tables" with nothing to verify end-to-end.
- **Giant tasks:** a week of work an agent can't finish in one context.
- **Fake dependencies:** serializing work that could run in parallel.
- **No acceptance criteria:** "done" is a matter of opinion.
- **Skipping prefactoring:** features built on top of awkward code.

## When NOT to Use

- Exploratory work where the shape is unknown — prototype first (`apply-throwaway-prototyping`).
- One-line fixes — just do them.
- Long-range roadmaps — use product roadmapping, then slice the near-term items.
