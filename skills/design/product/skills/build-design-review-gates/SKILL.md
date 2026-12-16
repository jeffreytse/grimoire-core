---
name: build-design-review-gates
description: Use when design work reaches engineering or production with inconsistent quality — missing states, skipped accessibility, unexplored alternatives — because nobody agreed when work gets reviewed, against what criteria, or who signs off, or when reviews exist but stall projects with endless rounds.
source: Robert G. Cooper, "Winning at New Products" (Stage-Gate model, 1986; 5th ed. 2017); UK Design Council, "The Double Diamond" (2005, revised 2019); W3C, WCAG 2.2 (2023); Google, "Engineering Practices — Code Review" (review criteria and turnaround norms); owl-listener/designer-skills design-review-process (MIT)
tags: [design-review, quality-gates, design-ops, approval-workflow, design-quality, designer, checklist]
related: [run-design-critique, design-code-review-process, review-ui-before-delivery, audit-accessibility, design-decision-rights-framework]
---

# Build Design Review Gates

Define a small number of review checkpoints, each with explicit entry criteria, a named approver, and a time box, scaled to project risk, so quality is checked at the moment it is cheapest to fix.

## Why This Is Best Practice

**Adopted by:** Stage-Gate checkpoints are the dominant product-development governance model in manufacturing and software; the Double Diamond's converge points are the design-industry equivalent; code review norms (Google's guide) show how criteria plus turnaround expectations keep review from becoming a bottleneck.
**Impact:** Problems found at concept stage cost a conversation; the same problem found in QA costs rework across design and engineering. Explicit criteria make reviews objective and fast.
**Why best:** No gates means quality depends on who happened to look. Heavyweight gates on every project create theatre and delay. Risk-scaled gates with checklists and time boxes balance both.

Sources: Cooper, *Winning at New Products* (2017); Design Council, Double Diamond (2019); WCAG 2.2; Google eng-practices

## Steps

### 1. Define the gates

A typical set (adapt, don't copy):
- **Gate 1 — Concept:** problem defined, evidence of user need, at least two directions explored, strategic fit agreed.
- **Gate 2 — Design:** patterns consistent with the design system, content in place (no lorem ipsum), responsive behavior defined.
- **Gate 3 — Pre-handoff:** all states (empty, loading, error, success, partial) and edge cases designed, WCAG 2.2 AA requirements annotated, engineering walkthrough done.
- **Gate 4 — Implementation QA:** build matches spec, interactions and accessibility verified in the real product.

### 2. Write criteria as a checklist

Each gate gets 5–8 yes/no criteria. Each criterion is checkable ("focus order annotated") not aspirational ("accessible"). The designer self-checks before requesting review.

### 3. Assign decision rights

Per gate: who reviews (peer, design lead), who approves, who is consulted (PM, engineering), who is informed. One approver per gate — committees stall.

### 4. Scale to risk

Tier projects: high risk (new flows, regulated, revenue-critical) → all gates; medium → gates 1, 3, 4; low (copy tweak, component reuse) → self-checklist plus gate 4. Publish the tiering rule so teams know upfront.

### 5. Time-box and record

Set a turnaround expectation (e.g. review within two working days) and a round limit. Record each gate outcome: pass / pass with conditions / rework, with the rationale.

### 6. Review the process itself

Quarterly, check: which issues escaped to production, which gate should have caught them, which criteria never fail (remove them).

## Rules

- Every gate has written entry criteria and one approver.
- Not every project needs every gate — tier by risk.
- Self-review against the checklist precedes peer review.
- Reviews are time-boxed; "pass with conditions" beats another round.
- Record outcomes and rationale.

## Examples

**Fintech transfer flow (high risk):** All four gates. Gate 3 caught that the error state for insufficient funds was undesigned and that the amount field had no accessible name.

**Marketing banner swap (low risk):** Self-checklist (contrast, alt text, token colors) plus a quick implementation check; no concept gate.

## Common Mistakes

- **Uniform heavy process** for every change — teams route around it.
- **Vague criteria** that turn reviews into opinion.
- **Approval by committee** with no tie-breaker.
- **Gates only at the end** — direction problems surface in QA.
- **Never pruning** criteria that no longer catch anything.

## When NOT to Use

- Running a feedback session to improve work in progress — use `run-design-critique`.
- A one-off final polish pass — use `review-ui-before-delivery`.
- Reviewing code changes — use `design-code-review-process`.
