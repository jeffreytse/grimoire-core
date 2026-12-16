---
name: design-holdout-acceptance-criteria
description: Use when an AI coding agent (or the same developer) will write both the code and its tests from one spec, when asked to "write tests for this module" that has no specification, or when generated tests all pass on the first try and nobody trusts that green means correct.
source: Barr, Harman, McMinn, Shahbaz, Yoo, "The Oracle Problem in Software Testing — A Survey", IEEE TSE (2015); Gojko Adzic, "Specification by Example" (Manning, 2011); Jimenez et al., "SWE-bench" (ICLR 2024) — held-out fail-to-pass tests; Goodhart's law; gal-a/qikly qikly skill (Apache-2.0)
tags: [acceptance-criteria, test-oracle, ai-generated-tests, specification, holdout-tests, ai-coding-agents]
related: [apply-goodharts-law, apply-test-driven-development, apply-deterministic-verifier-chain, apply-evaluation-driven-development, write-user-story]
---

# Design Holdout Acceptance Criteria

Split a specification into decisions the implementer must be told and consequences that are withheld from the implementer, then generate tests only from the withheld consequences, so passing them is evidence the code met the spec rather than echoed one reading of it.

## Why This Is Best Practice

**Adopted by:** Machine learning evaluation (train/test split); agent benchmarks such as SWE-bench, which grade patches with held-out fail-to-pass tests the model never sees; acceptance-test-driven development and specification by example, where acceptance examples are owned by someone other than the implementer.
**Impact:** When one reader writes both code and tests from the same ambiguous sentence, both inherit the same interpretation and the suite passes by construction. Tests derived from running the implementation are worse: they cannot disagree with a bug because the bug is their source (the test-oracle problem).
**Why best:** Holding out the criteria turns the suite into an independent check. Classifying each line as decision or consequence also surfaces ambiguities before code exists, when they are cheapest to settle.

Sources: Barr et al., IEEE TSE 41(5) (2015); Adzic (2011); Jimenez et al., SWE-bench (2024)

## Steps

### 1. Refuse to derive the oracle from the code

If asked for tests on a module with no spec, say once that values obtained by running the implementation are not a contract. Offer to draft a spec with the user, or — if they insist — write characterization tests and list every boundary and tie-break you copied from the code rather than were told.

### 2. Classify every spec line with one question

> Given only the requirements, could two competent developers legitimately disagree about this line?

- **Yes → decision.** Goes in the requirements the implementer reads (a threshold, unit, rounding rule, exemption).
- **No → consequence.** Goes in the withheld acceptance criteria (the exact boundary behavior an agreed rule implies, an identity that must hold, the case a careless reading gets wrong).

### 3. Watch for words that hide decisions

Settled: at least, at most, strictly, above, below, on or after. Not settled: nearest, breaks, exceeds, missing, invalid, malformed. "Rounded to the nearest cent" leaves the half-cent tie undecided — ask, then move the answer into the requirements.

### 4. Write criteria as values, not adjectives

"100 is accepted and 101 is rejected", not "reject large amounts". Name both sides of each boundary in one criterion.

### 5. Pair every requirement with a criterion

For each decision ask: what would a wrong implementation look like, and which criterion catches it? "Line total is quantity × unit price" pairs with "for every accepted row, line_total equals quantity × unit_price to the penny".

### 6. Make sure the data can reach every criterion

A criterion naming a value no fixture contains produces a test that passes whatever the code does. Add the rows.

### 7. Enforce the withholding in tooling

Keep criteria in a file or service the implementing agent cannot read; generate tests in a separate context. A prompt instruction "don't look at the tests" is not isolation.

### 8. Read non-convergence as a spec signal

- Same patch repeating, or two tests that flip-flop → a decision is hiding in the criteria; move it.
- A criterion that passes first try every time → probably a decision leaked into requirements, or unreachable data.
- Never loosen a criterion to get green.

## Rules

- No oracle from the implementation under test.
- Decisions are visible to the coder; consequences are not.
- Spot ambiguities yourself, but let the owner choose the answer.
- Every requirement has a criterion; every criterion has reachable data.
- Isolation is enforced by tooling, not instructions.

## Examples

**Wrong split:** Requirement "warn when following distance breaks the two-second rule"; withheld criterion "exactly 2.00 s does not warn". "Breaks" can mean below or at-or-below, so 2.00 s is a decision. Move "warn when headway is strictly below 2.00 s" into requirements; the criterion now records its consequence.

**Right split:** Requirement "keep at least 2.5 m"; withheld criterion "at exactly 2.5 m no violation is raised". "At least" already settles it.

**Dates:** Requirement "dates are YYYY-MM-DD"; withheld criterion "2026-02-30 is rejected because it is not a real date".

## Common Mistakes

- Running the code to discover "expected" values.
- Copying a criterion's boundary into the requirements just to get a run green — the check then proves nothing.
- Writing criteria for the two scary boundaries and leaving the rest of the spec unchecked.
- Keeping criteria in the same repo path or prompt the coding agent reads.
- Claiming holdout tests prove defect-detection power; they prove spec conformance, which is a different claim.

## When NOT to Use

- Legacy code with no spec where the goal is to freeze current behavior before a refactor — write characterization tests and label them as such.
- Pure exploratory spikes that will be thrown away.
- Trivial code where the spec has no ambiguous lines.
