---
name: resolve-code-review-feedback
description: Use when you (or an AI agent working for you) receive code review comments on a pull request — and the temptation is to agree with everything and apply each suggestion blindly, argue defensively, or leave comments unanswered, instead of checking each one against the code and responding with evidence.
source: Google Engineering Practices, "How to handle reviewer comments" (CL author's guide); Bacchelli & Bird, "Expectations, Outcomes, and Challenges of Modern Code Review," ICSE (2013); obra/superpowers (receiving-code-review), MIT
tags: [code-review, review-feedback, pull-requests, technical-rigor, collaboration, ai-coding-agents]
related: [review-pull-request, write-pull-request-description, refactor-for-simplicity, diagnose-software-bug, apply-verification-status-reporting]
---

# Resolve Code Review Feedback

Treat each review comment as a technical claim to verify: understand it, check it against the code, then fix it, discuss it with evidence, or respectfully push back — and close every thread explicitly.

## Why This Is Best Practice

**Adopted by:** Google's engineering practices include a CL author's guide on handling reviewer comments — don't take it personally, fix the code rather than explaining it away, and push back with reasons when you disagree. Modern code review at Microsoft, Google and in open source relies on threaded discussions that authors resolve explicitly. obra's Superpowers receiving-code-review skill applies the same rigor to AI agents, which tend toward performative agreement.
**Impact:** Bacchelli and Bird's study of code review at Microsoft found that beyond finding defects, review's main outcomes are knowledge transfer and shared understanding — which depend on authors engaging with comments rather than silently applying or ignoring them. Verifying suggestions before applying them avoids introducing bugs from incorrect reviewer assumptions.
**Why best:** The alternatives — accepting every suggestion ("You're absolutely right!") or defending every line — either import reviewer mistakes or block learning. Evidence-based responses keep the code correct and the discussion productive.

Sources: Google Engineering Practices, "How to handle reviewer comments" (google.github.io/eng-practices); Bacchelli & Bird, ICSE (2013); obra/superpowers `receiving-code-review`

## Steps

### 1. Read all comments before changing anything

Group them: bugs, design concerns, style, questions, optional suggestions ("nit"). Some comments interact; plan the order.

### 2. Make sure you understand each one

If a comment is unclear, ask a specific question instead of guessing: "Do you mean the retry should move into the client, or that we shouldn't retry at all?"

### 3. Verify each claim against the code

Check whether the reviewer is right: read the code path, run the test, reproduce the issue. Reviewers can lack context, too.

### 4. Respond to each comment

| Situation | Response |
|-----------|----------|
| Correct and in scope | Fix it; reply with what changed (link the commit) |
| Correct but out of scope | Agree, create a follow-up issue, link it |
| Unclear | Ask a clarifying question |
| Incorrect | Push back politely with evidence (test output, docs, reasoning) |
| Optional / preference | Apply if cheap and agreed; otherwise acknowledge and explain |

Skip performative agreement and defensive explanations — respond with facts and actions. If a code explanation was needed, consider whether the code itself should be clearer.

### 5. Apply YAGNI to "while you're at it" suggestions

Suggestions to add generality or features not needed now go to follow-up issues unless they're required for correctness.

### 6. Verify after changes

Re-run tests and checks after addressing feedback (`apply-verification-status-reporting`); make sure fixes didn't break other things.

### 7. Close the loop

Mark threads resolved only when addressed, summarize changes for the re-review, and request re-review.

## Rules

- Read all feedback before acting.
- Ask when unclear; don't guess.
- Verify each suggestion against the code before applying it.
- Respond to every comment with an action or reasoned reply.
- Push back with evidence when the reviewer is wrong.
- Re-verify after changes.

## Examples

**Reviewer: "This loop is O(n²); use a Set."** Check: n is capped at 20 by validation, but the Set is also clearer — apply it and reply "Switched to a Set (abc123)." **Reviewer: "Remove this null check, it's unnecessary."** Check: the field is optional in the API schema and nulls occur in production logs — reply with the schema link and a log sample, keep the check, add a test showing the null case.

## Common Mistakes

- **Performative agreement:** "Great catch!" then blindly applying incorrect advice.
- **Defensive replies:** arguing instead of checking.
- **Silent changes:** reviewers can't tell what was addressed.
- **Scope creep:** every suggestion implemented in this PR.
- **Resolving threads without action.**

## When NOT to Use

- Reviewing someone else's code — use `review-pull-request`.
- Writing the PR description — use `write-pull-request-description`.
- Disputes about team-wide standards — raise them in the team's standards process, not one PR.
