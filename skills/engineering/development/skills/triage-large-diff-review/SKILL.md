---
name: triage-large-diff-review
description: Use when a changeset is too large for a human to review line by line — an AI agent produced dozens of changed files, a long-lived branch or big refactor lands at once — and the reviewer needs to know which files deserve careful attention, which can be skimmed, and how to check that the skimmed part isn't hiding problems.
source: Google, "Engineering Practices — Code Review Developer Guide" (google.github.io/eng-practices); Alberto Bacchelli & Christian Bird, "Expectations, Outcomes, and Challenges of Modern Code Review" (ICSE 2013); SmartBear, "Best Kept Secrets of Peer Code Review" (2006); AIAG & VDA, "FMEA Handbook" (2019) — severity and detection ratings; NeoLabHQ/context-engineering-kit traiage-review (GPL-3.0)
tags: [code-review, review-triage, ai-generated-code, risk-based-review, reviewer-attention, large-changesets]
related: [review-pull-request, design-code-review-process, apply-fmea-analysis, refactor-ai-generated-code, audit-diff-coverage]
---

# Triage a Large Diff for Review

Rank the changed files of an oversized changeset by risk through several lenses — intent and story, blast radius, failure severity versus detectability, and declarative contract changes — review the top of the list in depth, and spot-check a random sample of the rest so the triage itself is audited.

## Why This Is Best Practice

**Adopted by:** Google's review guide tells reviewers to look at the most important part of a change first and to push back on oversized changes; Bacchelli & Bird found reviewers' main challenge is understanding the change, and that most review comments concern understandability rather than defects. FMEA's severity × detection rating is the standard way to prioritize where failures hurt and would go unnoticed.
**Impact:** Review effectiveness falls as diff size grows — the SmartBear/Cisco study found defect detection drops sharply beyond a few hundred lines per session. AI agents now routinely produce changes larger than that; without triage, reviewers skim everything equally and the risky 10% gets the same glance as renamed imports.
**Why best:** Splitting the change is still the first choice. When that isn't possible, directing limited attention by risk — and sampling the remainder to catch triage blind spots — beats both uniform skimming and rubber-stamping.

Sources: Google eng-practices; Bacchelli & Bird (2013); SmartBear (2006); AIAG & VDA FMEA Handbook (2019)

## Steps

### 1. Try to split first

If the change can be broken into smaller, independent PRs (refactor vs behavior change, per module), ask for that. Triage is for what remains.

### 2. Write the change story

In a few sentences: what the change is trying to achieve, the main design decisions, and the risks it introduces. Reviewing the story first lets the reviewer spot files whose changes don't fit it.

### 3. Exclude low-signal files from the risk ranking

Formatting-only, generated files, lockfiles, pure renames, and documentation go to a skim list (still verify they're what they claim — e.g., a "rename" with logic changes).

### 4. Rate remaining files through independent lenses

- **Intent fit:** would a misunderstanding of the requirement show up here?
- **Impact:** blast radius (how many callers, flows, users), exposure (public API, money, auth, data), uncertainty (novel or complex logic).
- **Failure:** severity if wrong × how unlikely tests or monitoring are to catch it. High severity + low detectability first.

Ratings can be done by a person or by separate AI reviewers, one per lens, so one bias doesn't dominate.

### 5. Always include declarative contract files

API schemas (OpenAPI, GraphQL, protobuf), DB migrations and ORM models, type/interface definitions, validation rules, config, dependency manifests, permission files. Small diffs here have outsized effects.

### 6. Merge into a priority list

Take the top few from each lens, deduplicate, add declarative files. This is the must-review list.

### 7. Spot-check a random sample of the rest

Randomly pick a handful of logic files not on the list and review them. If the sample turns up a real problem, the triage missed something — widen the review.

### 8. Record what was and wasn't reviewed

Note in the PR which files got deep review, which were skimmed, and which were sampled, so approval scope is explicit.

## Rules

- Ask to split before triaging.
- Rank by risk, not by file order or diff size.
- Declarative contract files are always on the must-review list.
- Prioritize high severity with low detectability.
- Random-sample the unreviewed remainder; a finding there expands the review.
- State the review scope in the approval.

## Examples

**Agent-generated feature:** A 64-file PR from a coding agent. The story highlighted a new refund flow. Triage put `refund_service.py`, the payments DB migration, the OpenAPI change, and the auth middleware tweak on the must-review list (11 files). The random sample of 5 others found a silently swallowed exception in a retry helper — which expanded review to all error-handling changes.

**Big refactor:** A module move touched 120 files. 108 were import-path updates (skim, verified by diff stats); review concentrated on the 12 with logic changes plus the build config.

## Common Mistakes

- **Uniform skimming** of every file.
- **Trusting the triage without sampling** the rest.
- **Ignoring small changes to schemas, migrations, and config.**
- **Letting one reviewer lens dominate** (only "what's complex", never "what's exposed").
- **Approving without stating scope,** implying everything was reviewed.

## When NOT to Use

- Normal-sized PRs a reviewer can read fully — use `review-pull-request`.
- Setting team review policy — use `design-code-review-process`.
- Cleaning up the AI-generated code itself — use `refactor-ai-generated-code`.
