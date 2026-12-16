---
name: apply-incremental-implementation
description: Use when implementing a feature or change that touches more than one file, picking up the next task from a plan, or about to write a large amount of code at once — especially as an AI coding agent — and you need to deliver it in thin slices that each compile, pass tests, and can be committed or rolled back on their own.
source: addyosmani/agent-skills incremental-implementation (MIT); Kent Beck, "Extreme Programming Explained" (2nd ed., 2004) — small steps; Jez Humble & David Farley, "Continuous Delivery" (2010); Martin Fowler, "Feature Toggles" (Pete Hodgson, martinfowler.com, 2017); DORA, "Accelerate" (2018) — small batches
tags: [incremental-delivery, vertical-slices, feature-flags, small-commits, ai-coding-agents, rollback]
related: [plan-vertical-slice-tasks, apply-small-batch-delivery, apply-feature-toggles, apply-goal-driven-execution, apply-trunk-based-development]
---

# Apply Incremental Implementation

Build each change as a cycle of thin slice → implement → test → verify → commit, choosing slices vertically, contract-first, or riskiest-first; keep the code compilable at every step, hide incomplete work behind flags with safe defaults, and make every slice easy to roll back.

## Why This Is Best Practice

**Adopted by:** Extreme Programming's small steps, Continuous Delivery's always-releasable mainline, and trunk-based development with feature toggles at companies like Google and Facebook. DORA research links small batch sizes to higher delivery performance.
**Impact:** Small verified slices localize failures to the last step, keep reviews small, and allow partial value to ship. For agents, writing hundreds of lines before running anything compounds errors that are then hard to untangle.
**Why best:** The alternatives — one big-bang change or horizontal layers built separately (all DB, then all API, then all UI) — delay feedback until integration. Thin, working slices give feedback every step.

Sources: addyosmani/agent-skills; Beck (2004); Humble & Farley (2010); Hodgson, "Feature Toggles" (2017); Forsgren, Humble & Kim, *Accelerate* (2018)

## Steps

### 1. Choose a slicing strategy

| Strategy | Use when |
|----------|----------|
| Vertical (preferred) | One thin path through UI → API → DB that a user can exercise |
| Contract-first | Teams or modules work in parallel — define the interface, then implement both sides |
| Risk-first | One unknown (new library, perf) could sink the plan — prove it first |

### 2. Run the increment cycle per slice

Implement the smallest piece → run tests and type checks → verify behavior → commit with a clear message.

### 3. One thing at a time

Don't mix refactoring with feature work in a slice (`apply-surgical-code-changes`).

### 4. Keep it compilable

Every commit builds and passes tests. Stub with explicit errors only behind flags, never on live paths.

### 5. Flag incomplete features

Ship dark behind a toggle defaulting to off (`apply-feature-toggles`); remove the flag when done.

### 6. Make slices reversible

Additive schema changes, backward-compatible APIs, no destructive migration in the same slice as code that depends on it.

## Rules

- Each slice compiles, passes tests, and is committed.
- Prefer vertical slices.
- Riskiest unknown first when one exists.
- Incomplete features behind safe-default flags.
- Never write a large batch before running anything.

## Examples

**Comment feature:** Slice 1: create and list plain-text comments end to end behind `comments_enabled=false`. Slice 2: edit/delete. Slice 3: mentions. Slice 4: notifications. Each slice was a PR under 200 lines; a migration issue in slice 2 was caught and reverted alone.

## Common Mistakes

- **Horizontal layering** before anything works end to end.
- **Big-bang commits** after hours of unrun code.
- **Broken intermediate states** on main.
- **Flags that are never removed.**
- **Mixing refactors into slices.**

## When NOT to Use

- One-line or single-file changes.
- Breaking a plan into tasks — use `plan-vertical-slice-tasks`.
- Release cadence and batch policy across a team — use `apply-small-batch-delivery`.
