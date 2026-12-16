---
name: apply-poka-yoke-mistake-proofing
description: Use when the same mistake keeps recurring in code, config, a schema, a deploy process, a runbook, or a form — two IDs get swapped, a step gets skipped, a filter gets forgotten — and the proposed fix is "document it", "add it to the checklist", or "be more careful".
source: Shigeo Shingo, "Zero Quality Control — Source Inspection and the Poka-Yoke System" (Productivity Press, 1986); Toyota Production System; Don Norman, "The Design of Everyday Things" (rev. 2013) — forcing functions; Alexis King, "Parse, don't validate" (2019); rainmanjam/poka-yoke poka-yoke and audit skills (MIT)
tags: [poka-yoke, mistake-proofing, error-prevention, defensive-design, forcing-functions, guardrails]
related: [apply-illegal-states-unrepresentable, apply-fail-fast, review-api-sharp-edges, prevent-destructive-agent-commands, configure-pre-commit-hooks]
---

# Apply Poka-Yoke Mistake-Proofing

Redesign the work so a likely mistake either cannot happen or announces itself the moment it does, using a device (type, constraint, hook, state machine) instead of an instruction someone has to remember.

## Why This Is Best Practice

**Adopted by:** Shingo developed poka-yoke within the Toyota Production System; it is a standard tool of lean manufacturing and Six Sigma. In software the same idea appears as type-driven design ("make illegal states unrepresentable", "parse, don't validate"), database constraints, protected branches, and Norman's forcing functions in UX.
**Impact:** Shingo's core claim is that people will always make mistakes, so the goal is to stop a mistake from becoming a defect. Training, docs, and checklists decay with turnover and fatigue; a device keeps working regardless of who is on shift.
**Why best:** Inspection after the fact (tests, review, monitoring) finds defects that already exist. Source inspection removes the condition that produces them, which is cheaper every time the action is repeated afterward.

Sources: Shingo (1986); Norman (2013); King, "Parse, don't validate" (lexi-lambda.github.io, 2019)

## Steps

### 1. Name the action and the actor

A device protects a specific action by a specific person or system: "an engineer re-runs the deploy job after it failed halfway", not "the pipeline".

### 2. Run the three detection lenses

| Lens (Shingo's setting function) | Question | Software devices |
|---|---|---|
| Contact | Can the wrong thing fit? | Branded/newtype IDs, units in types, discriminated unions, parse at the boundary |
| Fixed-value | Can an incomplete set or wrong count pass? | Exhaustive `switch` on enums, required fields, row-count guard on bulk writes, whole-config validation at boot |
| Motion-step | Can steps run out of order or be skipped? | Typestate/builders, state machines, transactions, idempotency keys, `defer`/RAII |

### 3. State each hazard as a mistake, not a person

"This signature lets a caller swap `fromAccount` and `toAccount`" — plus what happens when they do, whether it is silent, and what stops it today.

### 4. Pick the highest regulatory rung you can afford

1. **Control** — the mistake is impossible (won't compile, constraint rejects it, hook denies it).
2. **Warning** — possible but announced immediately (lint error, failing CI gate, assertion, confirmation naming the exact target).
3. **Detection** — found afterward (tests, monitoring, reconciliation).
0. **Not a device** — docs, comments, training, checklists.

If you settle below Control, write down what Control would cost (e.g. "a newtype touches 40 call sites").

### 5. Push the device toward the source

Prefer source inspection (type, schema, signature) over self-check (runtime validation) over successive check (review, QA).

### 6. Propose, then install

Show hazard → device → rung before changing an interface. After installing, leave a short comment naming the mistake the device prevents, so nobody "simplifies" it away.

### 7. Prove the device works

Attempt the mistake: the bad call must fail to compile, the bad row must be rejected, the hook must deny.

## Rules

- A rule in prose is rung zero; keep going until something enforces it.
- Prefer Control over Warning; justify every Warning.
- Name the mistake, never the person who made it.
- One device per hazard; record which rung it reaches.
- Verify the device by triggering the mistake.

## Examples

**Swapped IDs:** `transfer(from: string, to: string)` → `transfer(from: SourceAccountId, to: DestAccountId)` with smart constructors. Swapping now fails to compile (Control, contact lens).

**Forgotten tenant filter:** Instead of a review checklist item "always filter by org_id", the repository layer takes a `TenantScope` argument that every query requires, plus a database row-level-security policy (Control, contact lens).

**Destructive migration:** Instead of "remember to back up first", the migration runner refuses `DROP` statements unless the migration declares a verified backup ID (Control, motion-step lens).

**Delete-the-wrong-thing UI:** Replace "Are you sure?" with a confirmation that requires typing the resource name, plus undo within 30 seconds (Warning + recovery).

## Common Mistakes

- Calling a wiki page, CLAUDE.md line, or PR checklist a fix.
- Stopping at Detection (a test) when a type or constraint would make the bug unwritable.
- Generic confirmation dialogs that users click through without reading.
- Blaming the operator in the write-up, which hides the process flaw.
- Installing a device nobody verified actually blocks the mistake.

## When NOT to Use

- One-off actions that will never be repeated — the device costs more than the mistake.
- Exploratory prototypes whose interfaces will change next week.
- Mistakes whose consequences are trivial and instantly reversible.
