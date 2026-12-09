---
name: apply-code-review-checkpoints
description: Use when implementing a multi-step feature — alone or with AI agents — and review only happens once at the end on a huge diff, so defects introduced in early steps spread through later work before anyone looks at them.
source: Google Engineering Practices, "Small CLs" and "The Standard of Code Review"; Cohen et al., "Best Kept Secrets of Peer Code Review" (SmartBear, 2006) — Cisco review study; obra/superpowers (requesting-code-review), MIT
tags: [code-review, review-checkpoints, small-changes, ai-coding-agents, defect-prevention, continuous-review]
related: [review-pull-request, resolve-code-review-feedback, apply-subagent-driven-development, write-implementation-plan, apply-adversarial-design-review, apply-small-batch-delivery]
---

# Apply Code Review Checkpoints

Request review early and often — after each task, after each major feature, and before merging — on small, well-defined change ranges, and act on findings by severity before continuing.

## Why This Is Best Practice

**Adopted by:** Google's engineering practices favor small changes reviewed quickly; continuous review is standard in teams practicing trunk-based development and pair or mob programming. obra's Superpowers requires review checkpoints after each task in agent-driven development.
**Impact:** The SmartBear/Cisco study of 2,500 reviews (Cohen et al., 2006) found that reviewers' defect-finding effectiveness drops sharply beyond roughly 200–400 lines of code per review and with review sessions longer than about an hour — so small, frequent reviews find more defects than one large review. Catching a defect at the task where it was introduced prevents it from spreading into later tasks.
**Why best:** The alternative — one final review on a large diff — overwhelms reviewers and lets early mistakes compound. Checkpoint reviews keep each review small, focused and actionable.

Sources: Google Engineering Practices, "Small CLs" (google.github.io/eng-practices); Cohen, Teleki & Brown, "Best Kept Secrets of Peer Code Review" (SmartBear, 2006); obra/superpowers `requesting-code-review`

## Steps

### 1. Set the checkpoints

- **Mandatory:** after each task in a plan; after each major feature; before merging to the main branch.
- **Valuable:** when stuck, before a risky refactor, after fixing a complex bug.

### 2. Define the review range precisely

Give the reviewer an exact range (base and head commits or branch), what the change is supposed to do (task or spec), and what to focus on.

### 3. Keep each review small

Aim for a few hundred lines per review; split larger work into separate reviews.

### 4. Use a fresh reviewer

A person, or for agent work a separate reviewer session/subagent that sees the change and its requirements — not the author's whole conversation (`apply-adversarial-design-review` for high stakes).

### 5. Act on findings by severity

| Severity | Action |
|----------|--------|
| Critical (bugs, security, data loss) | Fix immediately, before continuing |
| Important (design, missing tests) | Fix before the next task |
| Minor (style, naming) | Fix now if cheap or note for later |

Verify each finding before acting; push back with evidence if the reviewer is wrong (`resolve-code-review-feedback`).

### 6. Don't skip checkpoints under time pressure

"It's simple" and "I'll review at the end" are the usual reasons defects slip through; a quick review at each checkpoint is cheaper than untangling issues later.

## Rules

- Review after each task, each major feature, and before merge.
- Give an exact change range and the intended behavior.
- Keep reviews to a few hundred lines.
- Use a reviewer with fresh context.
- Fix critical findings before moving on.
- Never skip a mandatory checkpoint.

## Examples

**Agent implementing a 6-task plan:** After task 2, a reviewer subagent is given `git diff abc123..def456` and the task's acceptance criteria. It flags a critical issue: the new query isn't scoped by tenant. Fixed immediately, before tasks 3–6 build on it. The final pre-merge review covers the whole branch but finds only minor naming issues.

## Common Mistakes

- **One giant final review:** reviewers skim; defects pass.
- **Unclear range:** reviewer reads the wrong commits.
- **Author-context reviewer:** inherits the author's blind spots.
- **Deferring critical findings:** later work builds on the bug.
- **Skipping "trivial" checkpoints.**

## When NOT to Use

- Single small changes — one normal review is enough.
- Pair or mob programming sessions where review is continuous.
- Reviewing someone else's finished PR — use `review-pull-request`.
