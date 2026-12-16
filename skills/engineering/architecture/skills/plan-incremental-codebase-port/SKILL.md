---
name: plan-incremental-codebase-port
description: Use when porting or rewriting a large codebase — new language, framework, or architecture — while the old code keeps changing on its base branch, and you need capped migration slices, a way to track drift from the base, and proof that the new implementation matches the old behavior.
source: Martin Fowler, "StranglerFigApplication" (2004) and "ParallelChange" (Danilo Sato, 2014); Michael Feathers, "Working Effectively with Legacy Code" (2004) — characterization tests; Joel Spolsky, "Things You Should Never Do, Part I" (2000); mutation testing literature (PIT, Stryker); garrytan/gstack port (MIT)
tags: [migration, rewrite, legacy-code, strangler-fig, parity-testing, mutation-testing]
related: [apply-strangler-fig-pattern, apply-parallel-change, apply-incremental-implementation, plan-api-deprecation, write-quality-constraints-contract]
---

# Plan Incremental Codebase Port

Split the port into ordered, size-capped slices that each land on the live base, keep a regular sync of base changes into the port, prove behavior with a parity suite comparing old and new outputs, check that the parity suite actually catches bugs (mutation audit), and ratchet so no new calls to the old code appear.

## Why This Is Best Practice

**Adopted by:** The strangler fig and parallel change patterns are the standard alternatives to big-bang rewrites; Feathers's characterization tests pin legacy behavior before changing it; Spolsky's essay is the classic warning about full rewrites. gstack's `/port` adds capped slices, drift tracking, and mutation-audited parity.
**Impact:** Big-bang rewrites freeze features, diverge from a moving base, and fail at cutover. Small slices that land continuously keep risk bounded; parity tests catch behavior differences; mutation audits reveal parity suites that would pass anything.
**Why best:** The alternatives — a long-lived rewrite branch, or trusting unit tests written for the new code — drift and miss regressions. Incremental, parity-verified slices make the port safe to stop or reverse.

Sources: Fowler (2004); Sato (2014); Feathers (2004); Spolsky (2000); PIT/Stryker docs; garrytan/gstack

## Steps

### 1. Inventory and order

Map modules and dependencies; plan slices leaf-first, each capped (e.g., a few thousand non-test lines) and independently landable.

### 2. Build a parity suite first

Characterization cases capturing current outputs for representative inputs; define explicit, expiring tolerances for known intentional differences.

### 3. Cut each slice onto the live base

Land behind routing or flags; old and new can coexist; each slice passes parity before merge.

### 4. Track drift

Regularly merge base changes into the port; list base edits to already-ported areas so they get re-ported; don't let sync debt accumulate.

### 5. Audit the parity suite

Inject mutations into the new code; the suite must catch the reachable ones. Strengthen cases where mutants survive.

### 6. Ratchet the old code

CI fails on new calls into legacy modules; track the remaining-gap count down to zero; then delete.

## Rules

- No big-bang branch.
- Parity before porting.
- Slices capped and landable.
- Sync base drift on a schedule.
- Prove the parity suite with mutations.
- Ratchet legacy usage downward.

## Examples

**Python 2 service to Go:** 14 slices, leaf utilities first. Parity harness replays 3,000 recorded requests against both; JSON float formatting differences allowed until a dated expiry. Mutation audit found the suite missed error-path differences — added cases. Legacy call count ratcheted from 412 to 0 over two quarters while features kept shipping.

## Common Mistakes

- **Long-lived rewrite branch.**
- **No parity oracle.**
- **Unbounded slices.**
- **Ignoring base changes** to ported code.
- **Trusting an untested parity suite.**

## When NOT to Use

- Replacing one component behind an interface — use `apply-strangler-fig-pattern`.
- Changing one API signature — use `apply-parallel-change`.
- Small codebases you can rewrite in days.
