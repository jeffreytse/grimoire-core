---
name: apply-deep-module-design
description: Use when designing or reshaping a module, class, package, or service interface — deciding what to expose, where a seam goes, or whether to split or merge modules — and the code tends toward many small shallow pieces with wide interfaces that leak their internals to every caller.
source: John Ousterhout, "A Philosophy of Software Design" (2018; 2nd ed. 2021) — deep modules; David Parnas, "On the Criteria To Be Used in Decomposing Systems into Modules," Communications of the ACM (1972); Michael Feathers, "Working Effectively with Legacy Code" (2004) — seams; Matt Pocock skills (codebase-design), MIT
tags: [deep-modules, information-hiding, interface-design, module-boundaries, seams, software-design]
related: [apply-reader-load-reduction, apply-encapsulation, apply-module-boundary-enforcement, refactor-for-simplicity, apply-low-coupling, apply-high-cohesion]
---

# Apply Deep Module Design

Design modules with small, simple interfaces hiding substantial implementation, test them through that interface, and add seams only where something actually varies.

## Why This Is Best Practice

**Adopted by:** Parnas's information-hiding criterion (1972) is foundational to software engineering education, and Ousterhout's "A Philosophy of Software Design," from his Stanford CS 190 course, popularized "deep modules" as a central design goal, widely cited in industry design discussions. Feathers's concept of seams is a standard tool for testable design.
**Impact:** Parnas showed that decomposing by design decisions likely to change — hiding each behind an interface — localizes the effect of change, unlike decomposing by processing steps. Ousterhout argues that interface complexity is a cost every caller pays, so a deep module pays back across all call sites and tests, while shallow modules add interface cost with little benefit.
**Why best:** The alternative — many tiny classes and pass-through layers each exposing their own interface — spreads knowledge and change across callers, a pattern Ousterhout calls "classitis." Deep modules concentrate change, bugs and testing in one place.

Sources: Ousterhout, "A Philosophy of Software Design" (2nd ed., 2021), ch. 4; Parnas, CACM 15(12) (1972); Feathers, "Working Effectively with Legacy Code" (2004); mattpocock/skills `codebase-design`

## Steps

### 1. Define the interface broadly

The interface is everything a caller must know: signatures, invariants, ordering constraints, error modes, configuration and performance characteristics. Write it down.

### 2. Measure depth

Depth = behavior callers get per unit of interface they must learn. Ask: Can I reduce the number of methods? Simplify parameters? Hide more decisions inside? Choose sensible defaults so common cases need no configuration.

### 3. Hide decisions likely to change

Put each volatile design decision (storage format, protocol, algorithm, vendor) inside one module (Parnas). Callers should not change when it changes.

### 4. Apply the deletion test

Imagine deleting the module. If complexity disappears, it was a pass-through — merge it. If complexity reappears across many callers, it earns its place.

### 5. Place seams where variation is real

One implementation means a hypothetical seam; two implementations (e.g., real and in-memory for tests, two vendors) make it real. Don't add interfaces for imagined future variation.

### 6. Test through the interface

Callers and tests should cross the same seam. If tests need to reach past the interface, the module is the wrong shape — reconsider the boundary.

## Rules

- Small interface, substantial implementation.
- The interface includes invariants, errors and ordering, not just types.
- Hide each volatile decision inside one module.
- Merge pass-through modules that fail the deletion test.
- Add seams only where something actually varies.
- Test through the public interface.

## Examples

**File-storage module:** Before: callers use `S3Client`, build keys, handle retries and choose content types — knowledge spread across 30 call sites. After: `Storage.save(name, bytes)` and `Storage.load(name)` hide key layout, retries, content types and the vendor; an in-memory adapter serves tests (a real second adapter, so a real seam). Changing vendor later touches one module.

## Common Mistakes

- **Classitis:** many tiny classes each with its own interface.
- **Pass-through layers:** methods that only forward calls.
- **Leaky interfaces:** callers must know internal formats or ordering.
- **Speculative seams:** interfaces with one implementation "for flexibility."
- **Testing internals:** tests that break on every refactor.

## When NOT to Use

- Hot paths where a thin, explicit interface is required for performance — measure first.
- Public APIs whose shape is fixed by external standards.
- Collapsing existing layers for readability — see `apply-reader-load-reduction`.
