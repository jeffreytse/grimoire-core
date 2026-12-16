---
name: apply-surgical-code-changes
description: Use when editing existing code — especially as an AI coding agent — and the diff starts to include reformatting, renamed variables, rewritten comments, opportunistic refactors, or deleted code unrelated to the request, making the change hard to review and risky to merge.
source: Andrej Karpathy, post on LLM coding pitfalls (X, January 2026); multica-ai/andrej-karpathy-skills "Surgical Changes" (MIT); Google Engineering Practices, "Small CLs" — separate refactorings from feature changes; Martin Fowler, "Refactoring" (2nd ed., 2018) — the two hats; Kent Beck, "Tidy First?" (2023)
tags: [minimal-diff, code-review, ai-coding-agents, refactoring-discipline, scope-control, maintainability]
related: [apply-assumption-surfacing, apply-goal-driven-execution, refactor-ai-generated-code, apply-small-batch-delivery, design-code-review-process]
---

# Apply Surgical Code Changes

Touch only the lines the task requires, match the surrounding style, clean up only what your own change made obsolete, and report — rather than fix — unrelated problems you notice, so every changed line traces back to the request.

## Why This Is Best Practice

**Adopted by:** Google's engineering practices ask authors to keep changes small and put refactorings in separate CLs from behavior changes; Fowler's "two hats" and Beck's *Tidy First?* both separate structural tidying from behavior changes. Karpathy named orthogonal edits as a core LLM failure ("they still sometimes change/remove comments and code they don't sufficiently understand as side effects").
**Impact:** Review effectiveness drops as diff size grows (SmartBear/Cisco review study: defect detection falls off sharply beyond a few hundred lines). Drive-by edits hide the real change, cause merge conflicts, and can silently change behavior in code the author didn't understand.
**Why best:** The alternatives — "while I'm here" cleanups or reformatting whole files — mix intents and make bugs hard to bisect. Surgical diffs are fast to review, safe to revert, and keep blame history meaningful.

Sources: Karpathy (2026); multica-ai/andrej-karpathy-skills; Google, "Small CLs" (google.github.io/eng-practices); Fowler, *Refactoring* (2018); Beck, *Tidy First?* (2023); SmartBear, "Best Kept Secrets of Peer Code Review" (2006)

## Steps

### 1. Bound the change before editing

List the files and functions the request needs. Anything else is out of scope by default.

### 2. Edit in the existing style

Match naming, quoting, formatting, error-handling and comment conventions even if you'd choose differently. Don't run a formatter over untouched lines.

### 3. Leave adjacent code alone

No renaming, comment rewording, import reordering, or refactoring of code that works. Don't remove comments or code you don't fully understand.

### 4. Clean up your own orphans only

Remove imports, variables, and helpers that your change made unused. Pre-existing dead code stays unless asked.

### 5. Report what you noticed

"Unrelated: `parseDate` ignores time zones; `utils/old.ts` looks dead." The user decides whether to fix it — in a separate change.

### 6. Audit the diff

Read the final diff; for each hunk ask "does this trace to the request?" Revert any that don't.

## Rules

- Every changed line traces to the request.
- Match existing style over personal preference.
- Separate refactors and formatting into their own changes.
- Remove only the orphans you created.
- Mention, don't fix, unrelated issues.

## Examples

**Bug fix with drift removed:** Asked to fix an off-by-one in pagination, an agent's diff touched 140 lines: the fix, renamed variables, rewrapped comments, and converted callbacks to async/await. Reverted to a 3-line fix plus a test; the async refactor was proposed as a separate PR.

**Orphan cleanup:** Replacing a custom `retry()` with the library's retry leaves the old helper unused — delete it, since this change orphaned it. A different unused helper from last year stays and is mentioned.

## Common Mistakes

- **"While I'm here" refactors** mixed into fixes.
- **Reformatting whole files** and burying the real change.
- **Deleting comments or code** you don't understand.
- **Style drift** — new code in a different convention from its neighbors.
- **Leaving your own orphans** behind.

## When NOT to Use

- The task is the refactor or reformat itself — then do it, in its own change.
- Greenfield files where no existing style exists.
- Simplifying AI-written code you are asked to clean up — use `refactor-ai-generated-code`.
