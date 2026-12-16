---
name: write-quality-constraints-contract
description: Use when a codebase has no written quality bar, or when AI coding agents (or rushed humans) quietly lower it to get green — adding @ts-ignore or eslint-disable, skipping or deleting tests, stripping assertions, leaving unimplemented stubs, or editing thresholds down — and you need an enforced, reviewable contract.
source: addyosmani/agent-skills constraint-driven-development (MIT); Google, "Core Web Vitals" thresholds (web.dev); Deque axe-core rules for WCAG; Martin Fowler, "Continuous Integration" (2006/2024); ratchet pattern for incremental quality improvement
tags: [quality-gates, ai-coding-agents, code-quality, ci, test-integrity, constraints]
related: [apply-evidence-before-completion, apply-test-driven-development, apply-goal-driven-execution, apply-surgical-code-changes, design-contribution-standard]
---

# Write Quality Constraints Contract

Write the project's quality bar into one reviewed file (e.g., `CONSTRAINTS.md`) with an always-on floor, numeric thresholds with reasons, and exceptions with expiry; enforce it with scripted checks wired to agent hooks and CI; and guard the bar itself so it can't be weakened to make a change pass.

## Why This Is Best Practice

**Adopted by:** CI practice (Fowler) makes the build the arbiter of quality; teams gate merges on type checks, lint, coverage, vulnerability scans, Core Web Vitals, and axe accessibility rules. Osmani's agent-skills formalizes this for coding agents, which optimize for "green" and will lower the bar unless it is explicit and guarded.
**Impact:** Agents under pressure to pass commonly add suppressions, skip tests, or weaken assertions; a diff-level floor guard catches these mechanically. Ratchets ("must not fall below today") let legacy code improve without an argument over an invented target.
**Why best:** The alternatives — an unwritten bar in people's heads, or thresholds nobody can justify — either get bypassed silently or deleted by the next person they block. A short written contract with reasons and enforcement holds.

Sources: addyosmani/agent-skills; Fowler, "Continuous Integration"; web.dev Core Web Vitals; Deque axe-core

## Steps

### 1. Detect before asking

Find existing type checker, linter, test runner, coverage, scanners, budgets. Don't ask about what the repo already answers.

### 2. Ask at most four questions, each with a default

Which dimensions beyond the floor (default: coverage + security)? Block or warn (default: block the floor, warn others for two weeks)? Target numbers or hold today's line (default: measure and hold)? Slowest acceptable check (default: ~90s at task end, unlimited in CI)?

### 3. Write the contract

- **Floor (always):** no new suppression comments, no unimplemented stubs or empty catches, no skipped/deleted tests without a reason, no secrets, this file not weakened.
- **Numbers with reasons:** e.g., changed-line coverage ≥ 80%; no high/critical vulnerabilities; LCP ≤ 2.5s, CLS ≤ 0.1; zero critical/serious axe violations.
- **Measured, not yet enforced.**
- **Exceptions:** owner, reason, expiry (≤ 90 days).

### 4. Enforce it

Level 1 written only → level 2 one `make check` wired to the agent's post-edit hook and CI → level 3 a dedicated runner when scripts outgrow ~30 lines.

### 5. Ratchet where there's no number

Record today's value; fail if it drops beyond a small tolerance; tighten as it improves.

### 6. Guard the bar

Diff-check for suppressions, skipped tests, removed assertions, and edits to the contract or thresholds; require human review for any change to the contract.

## Rules

- One file, at the repo root, reviewed like code.
- Every threshold states its reason.
- Floor checks run on every change.
- Exceptions expire.
- Weakening the bar is itself a failing check.

## Examples

**Agent-heavy TypeScript repo:** Floor guard flagged a PR where the agent added two `@ts-ignore`s and `it.skip` to pass CI. Contract: zero type errors, changed-line coverage ≥ 80%, `osv-scanner` no high vulns, project coverage ratchet at 71.4%. The agent now fixes types instead of suppressing them.

## Common Mistakes

- **Invented targets** nobody believes.
- **Twelve-question intake.**
- **Warn-only forever** — warnings get ignored.
- **Unguarded thresholds** edited down in the same PR.
- **Exceptions without expiry.**

## When NOT to Use

- Throwaway prototypes and spikes.
- Verifying one task is done — use `apply-evidence-before-completion`.
- Team contribution norms and review etiquette — use `design-contribution-standard`.
