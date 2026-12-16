---
name: run-backlog-refinement
description: Use when sprint planning stalls on unclear tickets, items keep growing or bouncing back mid-sprint, the team cannot estimate what the product owner brings, or the backlog has grown into hundreds of stale items nobody trusts.
source: Ken Schwaber & Jeff Sutherland, "The Scrum Guide" (2020) — Product Backlog refinement; Bill Wake, "INVEST in Good Stories" (2003); Mike Cohn, "Agile Estimating and Planning" (2005); Roman Pichler, "Agile Product Management with Scrum" (2010); deanpeters/Product-Manager-Skills backlog-refinement-advisor (CC BY-NC-SA 4.0)
tags: [backlog-refinement, scrum, definition-of-ready, product-owner, agile-team, sprint-predictability]
related: [plan-sprint, write-user-story, apply-story-splitting-patterns, apply-prioritization-framework, design-user-story-map]
---

# Run Backlog Refinement

Get the next one or two sprints' worth of backlog items ready — understood, small, testable — by applying one of four moves (clarify, split, spike, park) to each item in a short, regular session with the whole team.

## Why This Is Best Practice

**Adopted by:** Product Backlog refinement is defined in the Scrum Guide as an ongoing activity of the Scrum Team; it is standard in Scrum and Kanban teams at companies of every size and taught in Scrum.org and Scrum Alliance certifications.
**Impact:** Items that arrive at planning already understood and right-sized let the team commit to a coherent sprint goal; refining only the near horizon avoids wasted detail on work that will change.
**Why best:** The alternatives — detailing everything up front, or refining nothing until planning — either waste effort on items that never get built or turn sprint planning into a long requirements meeting with poor estimates.

Sources: Schwaber & Sutherland, *The Scrum Guide* (2020); Wake, "INVEST" (2003); Cohn, *Agile Estimating and Planning* (2005); Pichler, *Agile Product Management with Scrum* (2010)

## Steps

### 1. Set the horizon

Look only at items likely to enter the next one or two sprints. Beyond that, detail goes stale before it is used. Aim to cover a few items in depth rather than many in passing.

### 2. Bring the whole team

Product owner, developers, testers, and designers refine together. The people who will build the item are the ones who know whether it is ready.

### 3. For each item, ask what's missing

- **Why** and **what** unclear → **Clarify**: a short conversation with whoever knows, ending in acceptance criteria in plain words.
- Too big for one sprint → **Split** into thin vertical slices (`apply-story-splitting-patterns`).
- A technical or domain unknown blocks sizing → **Spike**: a time-boxed investigation (a day or two) that ends with a decision, not a deliverable.
- Not coming soon, or nobody can say why it matters → **Park**: leave it out of the near backlog.

### 4. Check against a lightweight definition of ready

The item has a clear user and value, acceptance criteria the team can test, no unresolved blocking dependency, and a size the team agrees fits in a sprint. Keep the checklist short; it is a conversation aid, not a gate to argue over.

### 5. Estimate and order

Size ready items (points, t-shirt, or count) and let the product owner order them by value and dependency.

### 6. Prune

Periodically delete or archive items untouched for several cycles. If an item matters, it will come back.

### 7. Time-box and repeat

Hold short sessions on a regular cadence (commonly weekly, or a small share of sprint capacity). Stop when the next sprint is covered.

## Rules

- Refine just in time — near-horizon items only.
- Every refined item has acceptance criteria written in plain language.
- Spikes are time-boxed and end in a decision.
- Parking or deleting is a legitimate outcome; a backlog that holds everything holds nothing.
- The developers, not the PO alone, decide whether an item is ready and how big it is.
- Detail grows as an item approaches the top of the backlog.

## Examples

**Planning keeps running over.** A team spent three hours per planning session debating tickets. They introduced a 45-minute weekly refinement covering only the next sprint's top ten items; planning dropped to under an hour and carryover fell.

**"Integrate with HR system"** arrived at refinement. Clarify revealed two different HR vendors; a one-day spike on the first vendor's API produced a split into "import employees once" and "sync changes nightly". The second was parked until customers asked.

## Common Mistakes

- **Refining the whole backlog** months ahead.
- **PO writes, team receives** — no conversation, so ambiguity survives to the sprint.
- **Definition of ready as a bureaucratic gate** that blocks reasonable work.
- **Open-ended spikes** that become hidden feature work.
- **Never deleting** — the backlog becomes a graveyard nobody reads.

## When NOT to Use

- Running the sprint planning event itself — use `plan-sprint`.
- Writing individual stories from scratch — use `write-user-story`.
- Deciding cross-quarter priorities — use `apply-prioritization-framework` or `design-now-next-later-roadmap`.
