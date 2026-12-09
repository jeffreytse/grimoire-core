---
name: refactor-for-simplicity
description: Use when code works but is harder to read, change, or review than it needs to be — speculative abstractions, duplicated decisions, dead code, defensive checks nobody needs — or when about to add a feature on top of a cluttered base and the diff keeps growing.
source: Kent Beck, "Extreme Programming Explained" (1999) — four rules of simple design; Martin Fowler, "Refactoring" (2nd ed., 2018); John Ousterhout, "A Philosophy of Software Design" (2018); pstack principles (laziness-protocol, subtract-before-you-add) and Addy Osmani agent-skills (code-simplification), MIT
tags: [refactoring, code-simplicity, yagni, dead-code, minimal-diff, maintainability]
related: [apply-reader-load-reduction, apply-chestertons-fence, apply-deep-module-design, apply-solid-principles, audit-technical-debt, review-pull-request]
---

# Refactor for Simplicity

Remove before you add: delete dead code and speculative layers, consolidate repeated decisions, and make the smallest change that solves the problem — without changing behavior.

## Why This Is Best Practice

**Adopted by:** Beck's rules of simple design and YAGNI ("You Aren't Gonna Need It") are core Extreme Programming practices; Fowler's "Refactoring" catalog is the standard reference; Google's engineering practices ask reviewers to reject over-engineering and code more complex than needed. Agent-workflow guides (pstack, Addy Osmani's agent-skills) apply the same rules to AI-generated code, which tends to add unnecessary layers.
**Impact:** Ousterhout argues that complexity is the main cost in software and accumulates from many small additions; removing it lowers the cost of every later change and review. Smaller diffs are reviewed faster and more thoroughly — Google's code review guidance recommends small changes precisely because large ones are reviewed less carefully.
**Why best:** The alternative — adding features on top of accumulated complexity, with "just in case" validators and abstractions — makes each change harder and riskier. Subtracting first gives a simpler base, so the new code is smaller and clearer.

Sources: Beck, "Extreme Programming Explained" (1999); Fowler, "Refactoring" (2018); Ousterhout, "A Philosophy of Software Design" (2018); Google Engineering Practices, "Small CLs"; backnotprop/pstack `principle-laziness-protocol`, `principle-subtract-before-you-add`; addyosmani/agent-skills `code-simplification`

## Steps

### 1. Pin behavior first

Make sure tests cover the behavior you'll touch. Simplification must not change behavior; if coverage is thin, add characterization tests first.

### 2. Subtract

Before adding anything, remove:
- Dead code, unused parameters, stale feature flags, commented-out blocks.
- Speculative abstractions with one implementation and one caller.
- Validators and guards for states that can't occur (keep checks at real boundaries — `apply-boundary-validation`).
- References and stubs with no remaining content.

Check each removal's purpose first (`apply-chestertons-fence`).

### 3. Consolidate decisions

When the same choice is made in several places, put it behind one source of truth and pass the result as a simple value.

### 4. Simplify what remains

Apply Beck's rules in order: passes the tests, reveals intention, no duplication, fewest elements. Rename for clarity, flatten nesting with early returns, inline one-use helpers, collapse pass-through layers (`apply-reader-load-reduction`).

### 5. Then add the new behavior

Build the change on the simpler base with the smallest diff that solves the problem. Design for observed usage, not speculative edge cases.

### 6. Keep changes reviewable

Separate pure refactors from behavior changes in different commits or PRs; run tests after each step.

## Rules

- Never change behavior while simplifying.
- Remove before you add.
- No abstraction without at least two real uses.
- No guards for impossible states; validate at boundaries.
- One source of truth per decision.
- Prefer the smallest diff that solves the problem.

## Examples

**Adding a discount type:** Existing code has an unused `DiscountStrategy` interface with one implementation, a validator re-checking amounts already validated at the API boundary, and discount rules duplicated in checkout and invoice code. Remove the interface and redundant validator, move rules into one function used by both, then add the new discount type as one new branch. The final diff is smaller than adding the feature onto the old structure.

## Common Mistakes

- **Refactoring without tests:** behavior silently changes.
- **Mixing refactor and feature:** reviewers can't see what changed behavior.
- **Removing without understanding:** deleting a guard that protected a real case.
- **"Elegant" boilerplate:** more layers in the name of flexibility.
- **Big-bang rewrites:** simplification done as one giant risky change.

## When NOT to Use

- Code under active incident response — stabilize first.
- Public APIs with external consumers — plan deprecation (`plan-api-deprecation`) instead of deleting.
- Performance-critical code where the complexity is measured and justified — benchmark before simplifying.
