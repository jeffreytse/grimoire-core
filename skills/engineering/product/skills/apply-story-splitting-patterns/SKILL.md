---
name: apply-story-splitting-patterns
description: Use when a user story or epic is too big to estimate, cannot be finished in one sprint, cannot be released independently, or keeps carrying over — and the team is tempted to split it by technical layer (front end, back end, database) instead of by user value.
source: Richard Lawrence & Peter Green, "The Humanizing Work Guide to Splitting User Stories" (Humanizing Work, 2009, updated 2020); Bill Wake, "INVEST in Good Stories" (2003); Mike Cohn, "User Stories Applied" (2004); deanpeters/Product-Manager-Skills user-story-splitting, epic-breakdown-advisor (CC BY-NC-SA 4.0)
tags: [story-splitting, user-stories, backlog-refinement, agile-team, invest, vertical-slicing, predictable-delivery]
related: [write-user-story, run-backlog-refinement, design-user-story-map, plan-vertical-slice-tasks, plan-sprint]
---

# Apply Story Splitting Patterns

Split an oversized story into thin vertical slices — each still delivering observable user value — by checking it against a fixed sequence of splitting patterns and choosing the split that exposes low-value work or produces evenly sized stories.

## Why This Is Best Practice

**Adopted by:** The Humanizing Work splitting patterns (Lawrence & Green) are among the most widely referenced story-splitting guides in the agile community and appear in Scrum Alliance and SAFe training material; Bill Wake's INVEST criteria are the standard definition of a good story.
**Impact:** Small, independent stories reduce carryover, give the team frequent feedback, and let the product owner drop the low-value pieces a good split reveals — often the biggest savings of the exercise.
**Why best:** Splitting by technical layer produces stories that deliver nothing on their own and cannot be prioritized by value; pattern-driven splitting keeps every slice end to end and makes the decision repeatable rather than a guess.

Sources: Lawrence & Green, Humanizing Work splitting guide; Wake, "INVEST in Good Stories" (2003); Cohn, *User Stories Applied* (2004)

## Steps

### 1. Check the story is worth splitting

Confirm it meets INVEST except for size: is it valuable to a user, and is the "why" clear? If the value is unclear, clarify or discard before splitting — splitting a bad story creates several bad stories.

### 2. Find the core complexity

Ask "what makes this big?" List the variations hidden in it: steps, rules, data types, input methods, operations, performance needs.

### 3. Walk the patterns in order until one fits

| # | Pattern | Ask | Split into |
|---|---------|-----|-----------|
| 1 | Workflow steps | Does it contain several steps? | A thin end-to-end path first, then enrich steps |
| 2 | Operations (CRUD) | Does "manage" hide create/read/update/delete? | One story per operation |
| 3 | Business rule variations | Different rules for different cases? | One rule first, others separately |
| 4 | Data variations | Different data types or sources? | One data type first |
| 5 | Data entry methods | Is the UI the complex part? | Simple input first, rich UI later |
| 6 | Major effort | Is the first case hard and the rest easy? | "Implement one" + "add the remaining" |
| 7 | Simple / complex | Is there a simplest useful version? | Core case first, variations later |
| 8 | Defer performance | Is speed or scale the hard part? | "Make it work", then "make it fast" |
| 9 | Spike | Is uncertainty blocking any split? | A time-boxed investigation, then re-split |

Multiple When/Then pairs in the acceptance criteria are a strong signal — each pair is often its own story.

### 4. Reduce to one complete slice

Apply the meta-pattern: list all variations, keep exactly one that works end to end, and make each other variation its own story.

### 5. Evaluate candidate splits

Prefer the split that (a) reveals stories you can deprioritize or drop, or (b) produces roughly equal-sized stories. If neither split helps, try the next pattern.

### 6. Re-check each new story against INVEST

Each must be independently valuable, estimable, small enough for a sprint, and testable with its own acceptance criteria.

## Rules

- Every split story must deliver something a user or stakeholder can observe.
- Never split by architectural layer or by team role.
- Try the patterns in order; earlier patterns usually give better splits.
- A spike is a last resort and must end in a decision plus a re-split.
- Keep the original epic as the parent so context is not lost.

## Examples

**"Admin can bulk-import users from CSV, Excel, or the HR system with field mapping."** Data variations: CSV first with a fixed column order (no mapping). Next: field mapping. Then Excel. HR-system sync became a separate epic. The PO realized Excel was rarely needed and dropped it.

**"Checkout supports discounts."** Business rules: percentage off first, then fixed amount, then stacking rules. Stacking turned out to be the risky part and was spiked for one day before splitting further.

## Common Mistakes

- **Layer splits** ("API story", "UI story") that each ship nothing.
- **Splitting to fit a sprint** without checking each part is still valuable.
- **Keeping every variation** — the point of splitting is to see what you can cut.
- **Endless spikes** that never produce a split.
- **Losing acceptance criteria** — each child story needs its own.

## When NOT to Use

- The story is already small and independently valuable — don't over-split.
- Breaking a story into technical tasks for engineers within a sprint — use `plan-vertical-slice-tasks`.
- Laying out the whole journey before choosing what to build — use `design-user-story-map`.
