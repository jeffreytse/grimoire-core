---
name: design-user-story-map
description: Use when a flat backlog has lost the big picture, the team cannot see how stories fit the user's end-to-end journey, release scope keeps arguing over individual tickets, or a new product or major flow needs a shared picture before anyone decides what to build first.
source: Jeff Patton, "User Story Mapping" (O'Reilly, 2014); Jeff Patton, "The New User Story Backlog Is a Map" (2008); Alistair Cockburn, walking skeleton (Crystal Clear, 2004); deanpeters/Product-Manager-Skills user-story-mapping, user-story-mapping-workshop (CC BY-NC-SA 4.0)
tags: [user-story-mapping, backlog, release-planning, product-manager, agile-team, shared-understanding, mvp-scoping]
related: [write-user-story, apply-story-splitting-patterns, design-now-next-later-roadmap, design-user-journey-map, plan-vertical-slice-tasks]
---

# Design a User Story Map

Lay out the user's journey left to right as activities and steps, hang the detailed tasks and alternatives under each step, then cut horizontal slices named for outcomes so the team agrees on the smallest end-to-end release that changes something for the user.

## Why This Is Best Practice

**Adopted by:** Jeff Patton's story mapping is a standard technique in agile product teams and is taught in Scrum Alliance and ICAgile product-ownership curricula; it is supported natively by tools such as Jira plugins, Miro, and Avion because teams use it so widely.
**Impact:** A flat backlog ranks items one by one and hides gaps in the flow; the map makes missing steps visible and lets teams release a thin, usable slice across the whole journey instead of a polished fragment that users cannot complete.
**Why best:** It combines narrative (the backbone reads as a story) with prioritization (vertical position), so scope conversations are about user outcomes rather than ticket-by-ticket haggling.

Sources: Patton, *User Story Mapping* (2014); Cohn, *User Stories Applied* (2004); Cockburn, *Crystal Clear* (2004)

## Steps

### 1. Frame the map

Name the user (one primary persona or segment), the goal they are trying to achieve, and the scope boundaries (where the journey starts and ends). Write the outcome you want for them in one sentence.

### 2. Build the backbone

Walk through the journey out loud, as a story ("first she…, then she…"). Write the big **activities** across the top, left to right in narrative order. Under each, write the **steps** — the user tasks — still in order. Use verb phrases from the user's point of view ("capture receipt", "submit report").

### 3. Fill the body

Under each step, list the details, alternatives, exceptions, and what can go wrong ("receipt is blurry", "multiple currencies"). Everything here is a candidate story. Higher means more essential.

### 4. Walk the map for gaps

Re-tell the story left to right with someone who knows users. Missing steps and edge cases surface here — add them. Check the map against evidence (interviews, analytics), not just team memory.

### 5. Slice by outcome

Draw horizontal lines to make release slices. Name each slice with the outcome it achieves ("a rep can get reimbursed for a single domestic receipt"), not a version number. The first slice must cross the whole backbone end to end — thin, but complete. Use Now / Next / Later when dates are uncertain.

### 6. Define how you will know each slice worked

For each slice, note the metric or observation that shows the outcome happened. That is what you check after release before committing the next slice.

### 7. Turn the top slice into stories

Write stories for the first slice (`write-user-story`), split anything too big (`apply-story-splitting-patterns`), and keep the map visible as the backlog's context.

## Rules

- The backbone is read left to right as a story; if it doesn't read as a story, re-order it.
- Steps are user tasks, not system components or UI screens.
- Every release slice spans the full backbone — no slice that ends mid-journey.
- Name slices for outcomes, not "MVP v1" or sprint numbers.
- Build the map collaboratively (product, design, engineering); a map made alone is just a diagram.
- The walking skeleton is a build tactic inside a slice, not a substitute for an outcome-named slice.

## Examples

**Expense reporting.** Backbone: capture receipt → create report → submit → approve → reimburse. First slice "a rep is reimbursed for one domestic receipt" includes photo capture, single-line report, manager approval by email, and manual payout — no OCR, no multi-currency. Those sit in the Next slice.

**Workshop with a new team.** Ninety minutes: 15 to frame, 30 to build the backbone with sticky notes, 30 to fill the body, 15 to slice. The team discovered nobody owned the "approve" activity, which had been missing from the backlog entirely.

## Common Mistakes

- **Backbone of features or screens** instead of user activities.
- **Slicing horizontally by layer** ("all of capture first") — users can't complete anything.
- **Version-numbered slices** with no outcome, so nobody can tell if a release succeeded.
- **One-person map** that the team never walked through.
- **Treating the map as a spec** to be frozen; it should change as you learn.

## When NOT to Use

- A single small feature with an obvious flow — write the stories directly.
- Mapping emotions and touchpoints across channels for experience design — use `design-user-journey-map`.
- Strategic sequencing across multiple products — use `design-now-next-later-roadmap`.
