---
name: write-pull-request-description
description: Use when opening a pull request or merge request (by hand or with an AI agent) and the description is empty, a list of commits, or "fixed stuff" — so reviewers can't tell why the change exists, how it works, how it was verified, or what could break if it merges.
source: Google Engineering Practices, "Writing good CL descriptions"; GitHub Docs, "Helping others review your changes"; Matt Pocock skills (pr), MIT
tags: [pull-request, code-review, pr-description, change-communication, git-workflow, reviewability]
related: [review-pull-request, propose-conventional-commit, design-code-review-process, apply-change-impact-analysis, write-release-note]
---

# Write Pull Request Description

Write a PR description that tells reviewers what changed and why, how the change works, the evidence that it works, and what could break — so review is fast and the history stays useful.

## Why This Is Best Practice

**Adopted by:** Google's engineering practices include a dedicated guide to CL (change list) descriptions, and GitHub's documentation recommends descriptions that explain purpose and testing; most mature teams use PR templates with summary, testing and risk sections. Agent-workflow collections (Matt Pocock's pr skill) apply the same structure to AI-generated PRs, adding evidence and merge-danger sections.
**Impact:** Google's guidance notes that CL descriptions become a permanent public record and are what future engineers search when they need to understand why code changed. Clear descriptions let reviewers focus on the right risks and reduce back-and-forth; stating verification evidence makes untested changes visible before merge.
**Why best:** The alternatives — empty descriptions or commit lists — force reviewers to reverse-engineer intent from the diff and leave future maintainers without the "why." A structured description gives context, evidence and risk in one place.

Sources: Google Engineering Practices, "Writing good CL descriptions" (google.github.io/eng-practices); GitHub Docs, "Helping others review your changes"; mattpocock/skills `pr`

## Steps

### 1. Write a title that says what the change does

Imperative, specific, standalone: "Add retry with backoff to payment webhook handler" — not "fix bug." Follow the repo's convention (e.g., Conventional Commits — `propose-conventional-commit`).

### 2. Summary: what and why

First lines: the problem or goal, and the approach. Link the issue or spec. Mention alternatives considered if the choice isn't obvious.

### 3. Show how it works

Help reviewers build a mental model fast — choose what fits:
- Pseudocode for logic or algorithms.
- A call tree for control flow.
- A short file tree for broad refactors.
- A diagram (e.g., Mermaid) for data or component flow.
- A small diff or code block for the key change.

### 4. Evidence: how you know it works

Tests added or run, before/after output, screenshots or recordings for UI, benchmark numbers for performance. State honestly what wasn't verified.

### 5. Merge danger: what could break

- **Reversibility:** one-way door (migration, data deletion, public API change) or two-way door (easy revert)?
- **Blast radius:** what else this touches (`apply-change-impact-analysis`).
- Rollout notes: feature flags, migration order, config changes, monitoring to watch.

### 6. Guide the review

Point reviewers to the files that matter most, call out areas you're unsure about, and keep the PR small enough to review in one sitting — split it if not.

## Rules

- Title states what the change does.
- Explain why, not just what.
- Include verification evidence; flag what's unverified.
- State reversibility and blast radius.
- Link the issue, spec or discussion.
- Keep PRs small; split large ones.

## Examples

**PR: "Add retry with exponential backoff to payment webhook handler"**
- Summary: 2% of webhooks fail on transient 503s from the provider and are lost (issue #412). Adds up to 5 retries with backoff and a dead-letter queue.
- How it works: call tree `handleWebhook → withRetry(processEvent) → on final failure: enqueueDeadLetter`.
- Evidence: new unit tests for retry and dead-letter paths; staging replay of 1,000 recorded webhooks with injected 503s — 0 lost.
- Merge danger: two-way door (flag `webhook_retry`); blast radius: payments only; watch dead-letter queue depth.

## Common Mistakes

- **"Fixed stuff":** no context for reviewers or future readers.
- **Commit list as description:** what, without why.
- **No evidence:** reviewers assume it was tested.
- **Hidden risk:** migrations or irreversible steps not called out.
- **Huge PRs:** reviews become rubber stamps.

## When NOT to Use

- Reviewing someone else's PR — use `review-pull-request`.
- Writing user-facing release notes — use `write-release-note`.
- Commit messages for individual commits — use `propose-conventional-commit`.
