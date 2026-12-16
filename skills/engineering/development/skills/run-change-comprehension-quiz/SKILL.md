---
name: run-change-comprehension-quiz
description: Use when a large change — often written by an AI agent over a long session — is about to be merged and the person accountable for it may not actually understand what changed, how it interacts with existing code paths, or what will now behave differently.
source: Roediger & Karpicke, "Test-Enhanced Learning" (Psychological Science, 2006) — retrieval practice; Bacchelli & Bird, "Expectations, Outcomes, and Challenges of Modern Code Review" (ICSE 2013) — understanding as the core review challenge; Google Engineering Practices, "What to look for in a code review"; Neeeophytee/finding-unknowns-skills change-quiz (MIT)
tags: [code-review, comprehension, ai-generated-code, merge-readiness, retrieval-practice, knowledge-transfer]
related: [design-code-review-process, refactor-ai-generated-code, apply-evidence-before-completion, write-agent-handoff]
---

# Run Change Comprehension Quiz

Before merging, produce a short report of what changed and how it interacts with existing code, then quiz the accountable person on the behaviors that would bite an unaware maintainer — and merge only when they pass.

## Why This Is Best Practice

**Adopted by:** Code-review research at Microsoft (Bacchelli & Bird) found that understanding the change is the main challenge reviewers face; Google's review guidance asks reviewers to understand every line they approve. Retrieval practice research shows that being tested on material produces deeper, more durable understanding than rereading it.
**Impact:** A diff shows surface; behavior lives in how the change meets existing code paths. When an agent writes a large change, the human can approve it while holding a wrong mental model — and then owns code they can't debug.
**Why best:** Rereading a diff feels like understanding but rarely tests it. A handful of prediction questions exposes gaps fast, and repeated failures signal that the change itself is too clever and should be simplified or split.

Sources: Roediger & Karpicke (2006); Bacchelli & Bird (2013); Google, "What to look for in a code review"; Neeeophytee/finding-unknowns-skills

## Steps

### 1. Write the report first, in four short sections

- **Context** — the problem this change set out to solve.
- **What changed** — grouped by intent (feature, fix, refactor), not by file.
- **How it interacts** — existing code paths touched, and what behaves differently even in files the diff doesn't show.
- **Intuition** — 2–3 mental-model updates ("retries are now idempotent because each request carries a key").

### 2. Write 5–8 questions aimed at blast radius

Mix recall ("what happens to in-flight jobs during deploy now?") with prediction ("a caller passes a stale token — what do they see?"). Weight toward deviations from the plan, edge cases, and interaction effects; skip trivia about names.

### 3. Ask one round at a time and grade honestly

For each miss, give the right answer and say which it is: a gap in the person's model, or a sign the change is too subtle.

### 4. Decide

- Pass → merge-ready.
- Fail → point to the report sections to reread, then a fresh variant quiz.
- Fails twice → recommend simplifying or splitting the change, not more quizzing.

## Rules

- Questions cover this change and its blast radius only.
- Never mark an answer correct out of politeness — a false pass defeats the purpose.
- The bar doesn't soften because the change is urgent.
- Report before quiz; the quiz tests understanding, not memory of a diff.
- The quiz-taker is the person who will own the code, not a proxy.

## Examples

**Agent-written caching layer (1,200 lines):** Q3: "User A updates their profile while user B's request is mid-flight — what does B see, and for how long?" The owner answers "the new value"; correct answer is the stale value for up to the 60s TTL because invalidation is per-node. Flagged as a model gap; also suggested documenting the staleness window. Second-round pass; merged.

**Split recommended:** Owner misses three of six questions twice, all about an implicit ordering dependency between two migrations. Recommendation: split into two PRs and make the ordering explicit.

## Common Mistakes

- **Trivia questions** — "what's the new function called?" tests nothing that matters.
- **Quiz without report** — tests whether they read the diff, not whether they understand the system.
- **Generous grading** — partial answers counted as passes.
- **Endless rounds** — after two failures the problem is the change.
- **Only on AI code** — large human-written changes carry the same risk.

## When NOT to Use

- Small, self-explanatory diffs a reviewer can fully hold in mind.
- Mechanical changes (formatting, dependency bumps with no behavior change).
- Teaching general concepts unrelated to a specific change.
