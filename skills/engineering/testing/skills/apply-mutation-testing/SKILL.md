---
name: apply-mutation-testing
description: Use when a test suite has high line coverage but you doubt it would catch real bugs — especially for security-critical logic like access checks, arithmetic, fee calculations, input validation, or cryptographic code — and you need to find which changes to the code the tests fail to notice.
source: DeMillo, Lipton & Sayward, "Hints on Test Data Selection" (IEEE Computer, 1978); Jia & Harman, "An Analysis and Survey of the Development of Mutation Testing" (IEEE TSE, 2011); Petrović & Ivanković, "State of Mutation Testing at Google" (ICSE-SEIP 2018); Just et al., "Are Mutants a Valid Substitute for Real Faults in Software Testing?" (FSE 2014); trailofbits/skills mutation-testing, genotoxic, vector-forge (CC-BY-SA-4.0)
tags: [mutation-testing, test-quality, surviving-mutants, test-adequacy, security-testing, coverage-gaps]
related: [audit-test-coverage, audit-diff-coverage, write-unit-test, apply-property-based-testing, validate-cryptographic-implementation]
---

# Apply Mutation Testing

Inject small deliberate faults (mutants) into the code, run the tests against each, and investigate every mutant that survives — it is either an equivalent change or a real testing gap that might be hiding a bug.

## Why This Is Best Practice

**Adopted by:** Google runs mutation testing in code review at scale (Petrović & Ivanković, ICSE-SEIP 2018), surfacing surviving mutants on changed lines; mature tools exist across ecosystems (PIT for Java, Stryker for JS/.NET, mutmut, cargo-mutants, slither-mutate and others for Solidity).
**Impact:** Just et al. found mutant detection correlates with real-fault detection more strongly than coverage does. Line coverage only shows code ran; a surviving mutant shows an assertion is missing.
**Why best:** Coverage can be gamed by tests that assert nothing. Mutation score measures whether tests constrain behavior — the property that matters for catching regressions and bugs in security logic.

Sources: DeMillo et al. (1978); Jia & Harman, TSE 2011; Petrović & Ivanković, ICSE-SEIP 2018; Just et al., FSE 2014; trailofbits/skills mutation-testing

## Steps

### 1. Scope the campaign

Pick high-value code: access control, arithmetic, parsers, state transitions, crypto. Full-codebase runs are slow; start with critical modules or changed lines.

### 2. Make the suite fast and green

Mutation testing runs the suite once per mutant. Ensure tests pass and set timeouts; use test selection per file where the tool supports it.

### 3. Run and classify results

- **Killed** — tests failed (good).
- **Survived** — tests passed despite the change; investigate.
- **Timeout** — inconclusive, not evidence of coverage.

### 4. Investigate survivors by consequence

Prioritize by what the code does, not by mutant type: a surviving operator swap in a fee calculation outranks a removed log line. For each survivor ask: does the path execute in tests? Is the outcome asserted? Is the error handling masking the change?

### 5. Rule out equivalent mutants

Some mutants do not change behavior (e.g., `i < n` vs `i != n` in a loop where both terminate identically). Prove equivalence before dismissing.

### 6. Kill real survivors — or find the bug

Add the missing assertion or test case. Sometimes the survivor reveals that the original code is wrong (the "mutant" is actually correct), or that a check is dead. Treat those as findings.

### 7. Track and integrate

Report mutation score for critical modules; run incrementally on changed code in CI or review.

## Rules

- Survivors are investigated, never ignored.
- Equivalence must be argued, not assumed.
- Prioritize survivors by the consequence of the mutated code.
- Timeouts are not kills.
- Start with critical code; expand as budget allows.

## Examples

**Access control:** Mutant replacing `onlyOwner` check `msg.sender == owner` with `true` survives — no test calls the function from a non-owner. Added a negative test.

**Boundary:** `if (amount > limit)` mutated to `>=` survives → no test at exactly `limit`. The spec says "up to and including limit," so the original is right; added the boundary test. In another module the same survivor revealed the code was wrong.

**Crypto test vectors:** Mutating a tag-length check in an AEAD decryptor survives the KAT suite → added Wycheproof truncated-tag vectors that kill it.

## Common Mistakes

- **Chasing 100% mutation score** across the whole codebase — focus on critical logic.
- **Dismissing survivors as equivalent** without proof.
- **Running on a slow or flaky suite** — results become noise.
- **Treating mutation type severity as risk** — context determines importance.

## When NOT to Use

- No meaningful test suite exists yet — write tests first (`write-unit-test`).
- Exploratory prototypes and throwaway code.
- When only line coverage is needed for a compliance gate — use `audit-test-coverage`.
