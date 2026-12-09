---
name: write-code-review-comments
description: Use when writing comments on someone's pull request — as a human reviewer or an AI review agent — and comments tend to be long, hedged, vague about location, or unclear about whether they block the merge, so authors waste time decoding them or argue over nits.
source: Conventional Comments specification (conventionalcomments.org, Paul Slaughter); Google Engineering Practices, "How to write code review comments"; caveman agent skills (caveman-review, JuliusBrussee/caveman), MIT
tags: [code-review, review-comments, conventional-comments, pull-requests, feedback, ai-review-agents]
related: [review-pull-request, resolve-code-review-feedback, apply-code-review-checkpoints, apply-concise-agent-output, design-code-review-process]
---

# Write Code Review Comments

Write each review comment as one labeled, located, actionable line — severity or type, exact location, the problem, and the fix — so authors can act immediately and know what blocks the merge.

## Why This Is Best Practice

**Adopted by:** Conventional Comments (labels such as `issue`, `suggestion`, `nitpick`, `question`, `praise`, with `blocking`/`non-blocking` decorations) is used by teams at GitLab and many other organizations; Google's engineering practices guide reviewers to be courteous, explain why, and label optional comments (e.g., "Nit:"). The caveman skills apply the same format to AI review agents as terse one-line comments.
**Impact:** Google's guidance notes that unlabeled comments leave authors unsure what is required, slowing reviews; labeling severity lets authors fix blockers first and skip optional nits. Short comments with exact locations and concrete fixes reduce back-and-forth rounds.
**Why best:** The alternatives — paragraphs of hedged prose ("I noticed that maybe you might want to consider…") or vague notes ("this looks off") — hide the problem and its importance. A consistent label-location-problem-fix format makes every comment scannable and actionable.

Sources: conventionalcomments.org; Google Engineering Practices, "How to write code review comments" (google.github.io/eng-practices); JuliusBrussee/caveman `caveman-review`

## Steps

### 1. Choose the label

| Label | Meaning | Blocks merge? |
|-------|---------|---------------|
| `issue` / bug | Broken behavior, security problem, data risk | Yes |
| `suggestion` / risk | Works but fragile or improvable | Usually no — say if blocking |
| `nitpick` | Style, naming, micro-optimization | No |
| `question` | Genuine question, not a disguised demand | No (until answered) |
| `praise` | Something done well, once, specific | No |

Add `(blocking)` or `(non-blocking)` when not obvious.

### 2. Point to the exact location

`path:line` or the line in the diff; name the symbol in backticks.

### 3. State the problem and the fix in one or two sentences

"`items` can be nil here (from `fetchItems` on timeout) — this panics. Guard with `if items == nil { return }` or return an empty slice from `fetchItems`." Say why when it isn't obvious.

### 4. Drop filler

No "I noticed that…," "it seems like…," "just a thought, but…," and no restating what the line does. If unsure, ask a `question` instead of hedging.

### 5. Keep it about the code

Describe observable behavior ("this panics if…"), not the person ("you forgot…").

### 6. Summarize at the top

One summary comment: overall verdict, the blocking items, and any praise — instead of repeating "looks good overall" on every line.

## Rules

- Every comment has a label; blocking status is clear.
- Every comment has an exact location.
- State problem and fix concisely; explain why when needed.
- Use `question` for uncertainty instead of hedging.
- Comment on code behavior, not the author.
- Put the overall verdict in one summary comment.

## Examples

- `issue (blocking): api/users.go:L84 — `limit` is user-controlled and unbounded; a request with limit=10^7 loads the whole table. Cap at 100.`
- `suggestion (non-blocking): cache.ts:L22 — `setTimeout` retry swallows the error; log it before retrying.`
- `nitpick: utils.py:L10 — `tmp` → `parsed_rows`.`
- `question: Why fetch config on every request instead of at startup?`

## Common Mistakes

- **Unlabeled comments:** authors treat nits as blockers or blockers as nits.
- **Essays:** the fix buried in paragraph three.
- **Vague location:** "somewhere in the handler."
- **Hedged demands:** "maybe consider…" for a real bug.
- **Personal phrasing:** "you forgot," "why would you."

## When NOT to Use

- Deciding what to look for in a review — use `review-pull-request`.
- Responding to comments on your own PR — use `resolve-code-review-feedback`.
- Design-level disagreements needing discussion — talk synchronously, then record the outcome.
