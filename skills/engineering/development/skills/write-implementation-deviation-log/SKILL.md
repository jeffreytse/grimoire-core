---
name: write-implementation-deviation-log
description: Use when building against an agreed plan or spec — especially in a long or autonomous AI-agent session — and reality keeps forcing small decisions the plan didn't cover, so you need to keep moving without silently improvising or stopping for every question.
source: PMI, "PMBOK Guide" — change and issue logs; FDA/ICH E6 Good Clinical Practice — protocol deviation recording; Kent Beck, "Extreme Programming Explained" (2nd ed., 2004) — reversible decisions; Neeeophytee/finding-unknowns-skills implementation-notes (MIT)
tags: [implementation-notes, plan-deviations, ai-coding-agents, decision-log, handoff, reversibility]
related: [write-implementation-plan, write-agent-handoff, apply-assumption-surfacing, apply-verification-status-reporting]
---

# Write Implementation Deviation Log

Keep a short running file during the build that records every departure from the plan, every edge case found, and every question needing a human — taking the most reversible option for small forks and stopping only for irreversible or scope-changing ones.

## Why This Is Best Practice

**Adopted by:** Regulated fields require deviations from an approved protocol to be recorded with reason (clinical trials under ICH GCP; project change logs under PMBOK). Agent-coding practitioners apply the same idea to long autonomous sessions, where no plan survives contact with the code.
**Impact:** Without a log, reviewers see a diff that disagrees with the plan and can't tell whether it was a deliberate judgment or a mistake; the next attempt repeats the same discoveries. With one, the reviewer reads five lines and knows exactly which choices to check.
**Why best:** The alternatives both fail — blocking on the user for every reversible fork wastes their attention and stalls the work; silent improvisation hides decisions where they are hardest to find. Logging conservatively-made decisions keeps momentum and reviewability.

Sources: PMBOK Guide; ICH E6 GCP; Beck (2004); Neeeophytee/finding-unknowns-skills

## Steps

### 1. Create the log at the start

`implementation-notes.md` with three headings: **Deviations**, **Discovered edge cases**, **Questions for review**.

### 2. When the plan doesn't cover a fork, classify it

| Fork type | Action |
|-----------|--------|
| Reversible, in scope | Take the conservative (easiest to undo) option, log it, continue |
| Irreversible or scope-changing (schema migration, public API, data deletion, new dependency) | Log under Questions, stop at a safe checkpoint, ask |

### 3. Log each deviation in 2–3 lines

What the plan said · what was done instead · why · what it would take to revisit.

### 4. Log edge cases even when handled

They are exactly the unknowns the next plan should account for.

### 5. Close with a summary

Five lines: number of deviations, the one most likely to be revisited, edge cases found, open questions, and what the next session should read first. Link the file from the PR or handoff.

## Rules

- An unlogged deviation is worse than no log — the file claims completeness.
- "Conservative" means reversible, not simplest.
- Entries stay short; this is working memory, not documentation.
- Irreversible choices are never made silently.
- Durable rationale graduates to an ADR or design doc; the log itself can be discarded after review.

## Examples

```markdown
## Deviations
- Plan: store prefs in `users` table. Did: new `user_prefs` table.
  Why: `users` is replicated to analytics; adding JSON column breaks
  their schema. Revisit: one migration to merge if analytics drops it.
- Plan: debounce 300ms. Did: 500ms. Why: 300ms still fired twice on
  Android IME composition. Revisit: one constant.

## Discovered edge cases
- Empty locale string from older clients → treated as `en`.

## Questions for review
- Pagination cursor format is public API — kept opaque base64; confirm
  before release. (Work stopped here; rest of feature done.)
```

## Common Mistakes

- **Logging only at the end** — reconstructed entries miss the small forks that matter.
- **Essays instead of entries** — nobody reads a three-paragraph deviation.
- **Treating irreversible choices as conservative** — a migration is never the reversible option.
- **Blocking on trivia** — asking the user to pick a variable name defeats the purpose.
- **Leaving it out of the PR** — the reviewer never sees it.

## When NOT to Use

- Small changes with no written plan — there is nothing to deviate from.
- Exploratory spikes where the plan is expected to change wholesale.
- Recording long-lived architectural rationale — use `write-adr`.
