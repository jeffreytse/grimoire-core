---
name: apply-one-way-two-way-door-test
description: Use when deciding how much analysis, approval, or human sign-off a decision needs — teams or AI agents either stall waiting for permission on easily reversible choices, or rush irreversible ones like deleting data, signing contracts, or public launches with the same casual speed.
source: Jeff Bezos, Amazon 2015 Letter to Shareholders — Type 1 and Type 2 decisions; Amazon Leadership Principle "Bias for Action"; Avinash Dixit & Robert Pindyck, "Investment under Uncertainty" (1994) — irreversibility; pstack (principle-never-block-on-the-human), MIT
tags: [decision-making, reversibility, bias-for-action, delegation, risk-management, agent-autonomy]
related: [apply-premortem, design-decision-rights-framework, prevent-destructive-agent-commands, apply-ooda-loop, apply-regret-minimization]
---

# Apply One-Way/Two-Way Door Test

Classify each decision as a two-way door (reversible — decide fast, delegate, proceed and report) or a one-way door (irreversible or costly to undo — slow down, analyze, and get the right approval).

## Why This Is Best Practice

**Adopted by:** Bezos introduced Type 1 (one-way door) and Type 2 (two-way door) decisions in Amazon's 2015 shareholder letter, and the framework is used across Amazon and widely in technology companies for decision delegation; it underlies Amazon's "Bias for Action" leadership principle. The economics of irreversibility (Dixit & Pindyck) explain why irreversible commitments warrant more caution. Agent-workflow guidance (pstack's "never block on the human") applies it to AI agents: proceed on reversible work, confirm irreversible actions.
**Impact:** Bezos warned that as organizations grow they tend to apply heavyweight Type 1 processes to all decisions, causing slowness and risk aversion, while most decisions are actually reversible. Matching process weight to reversibility speeds up the many small decisions and concentrates care where mistakes can't be undone.
**Why best:** The alternatives — one approval process for everything, or uniform speed — either stall progress or invite irreversible mistakes. The door test is a simple, shared rule for how much process each decision deserves.

Sources: Bezos, Amazon.com 2015 Letter to Shareholders; Amazon Leadership Principles, "Bias for Action"; Dixit & Pindyck, "Investment under Uncertainty" (Princeton University Press, 1994); backnotprop/pstack `principle-never-block-on-the-human`

## Steps

### 1. Ask: can we undo it, and at what cost?

Consider time, money, data, reputation, legal commitments and trust. If undoing is cheap and quick, it's a two-way door; if impossible or very costly, it's a one-way door.

### 2. Two-way door — move fast

- Decide with roughly 70% of the information you wish you had.
- Delegate to the person (or agent) closest to the work.
- Proceed, then present: do it, explain why, and make it easy to revert.
- Monitor results and reverse quickly if wrong.

### 3. One-way door — slow down

- Gather more information and alternatives; run a premortem (`apply-premortem`).
- Involve the right decision-makers (`design-decision-rights-framework`).
- Look for ways to make it reversible: pilots, staged rollouts, feature flags, backups, contract exit clauses.

### 4. Convert one-way doors into two-way doors where possible

Break big irreversible decisions into reversible steps (test market before national launch; backup before data migration).

### 5. Encode the rule for teams and agents

Write down which decision types are two-way (proceed without approval) and which are one-way (require approval). For AI agents, enforce one-way-door confirmations in tool permissions (`prevent-destructive-agent-commands`).

### 6. Review mistakes in both directions

In retrospectives, check for slow two-way decisions (missed speed) and rushed one-way decisions (avoidable damage), and adjust the classification.

## Rules

- Classify by reversibility and cost of undoing.
- Two-way doors: decide fast, delegate, proceed and report.
- One-way doors: analyze, consult, get the right approval.
- Turn one-way doors into two-way doors whenever possible.
- Don't apply heavyweight process to reversible decisions.
- Enforce agent confirmations for one-way actions in tooling.

## Examples

**Product team decisions:** Changing button copy, adjusting a feature flag's rollout from 5% to 10%, or reorganizing a backlog — two-way doors decided by the team that day. Deleting customer data, changing pricing for existing customers, or signing a three-year vendor contract — one-way doors that go to the product director with a written analysis; the pricing change is first piloted in one region to make it more reversible.

## Common Mistakes

- **Everything treated as one-way:** endless approvals for reversible choices.
- **Underestimating irreversibility:** reputational and data effects ignored.
- **No revert path for two-way doors:** "reversible" in theory only.
- **Asking agents to confirm everything:** humans rubber-stamp, real risks slip through.
- **Never revisiting classifications.**

## When NOT to Use

- Emergencies needing immediate action regardless of reversibility — follow incident protocols.
- Legally regulated decisions with mandated approval processes.
- Deciding between options on merit — use analysis frameworks once the process weight is set.
