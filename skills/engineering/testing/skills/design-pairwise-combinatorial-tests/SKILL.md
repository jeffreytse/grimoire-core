---
name: design-pairwise-combinatorial-tests
description: Use when a feature, form, API endpoint, or configuration has several independent inputs or options and testing every combination is impossible — the test matrix explodes, testers pick combinations by gut feel, or bugs keep appearing only when two specific settings meet.
source: NIST SP 800-142, Kuhn, Kacker, Lei, "Practical Combinatorial Testing" (2010); Kuhn, Wallace, Gallo, "Software Fault Interactions and Implications for Software Testing", IEEE TSE (2004); Microsoft PICT (github.com/microsoft/pict) documentation; ISTQB Foundation syllabus — equivalence partitioning, boundary value analysis, pairwise testing; omkamal/pypict-claude-skill pict-test-designer (MIT)
tags: [pairwise-testing, combinatorial-testing, test-design, equivalence-partitioning, test-matrix, pict]
related: [design-test-strategy, apply-property-based-testing, design-synthetic-test-data, write-gherkin-scenarios]
---

# Design Pairwise Combinatorial Tests

Model a system's inputs as parameters with partitioned values and constraints, then generate the smallest set of test cases that covers every pair of values (or every t-way tuple where risk demands it), each with an expected result decided before execution.

## Why This Is Best Practice

**Adopted by:** NIST's combinatorial testing program (ACTS tool), Microsoft (PICT is an internal tool released as open source), and the ISTQB syllabus, which teaches pairwise testing alongside equivalence partitioning and boundary value analysis as a standard black-box technique.
**Impact:** Kuhn et al. studied failure reports across several real systems and found that most failures were triggered by a single parameter or the interaction of two, and none in their data required more than six interacting parameters. Covering all pairs therefore catches a large share of interaction bugs with a test count that grows roughly logarithmically in the number of parameters instead of exponentially.
**Why best:** Exhaustive testing is infeasible past a handful of options; ad-hoc selection leaves pairs uncovered without anyone noticing. A pairwise generator gives a provable coverage guarantee, and the explicit model makes the test design reviewable.

Sources: NIST SP 800-142 (2010); Kuhn, Wallace, Gallo, IEEE TSE 30(6) (2004); Microsoft PICT documentation; ISTQB CTFL syllabus

## Steps

### 1. Name the parameters

List every input that can vary independently: function arguments, form fields, feature flags, environment (OS, browser, locale), configuration options, and prior state (e.g. failed-attempt count). Leave out anything held constant for this test scope.

### 2. Partition each parameter into values

Apply equivalence partitioning: one representative per class of inputs that the system should treat the same way. Add boundary values where an ordering exists (0, 1, max, max+1). Keep 2–5 values per parameter; every extra value multiplies the suite.

### 3. Write the constraints

Encode combinations that cannot exist or are not meaningful — `IF [OS] = "iOS" THEN [Browser] <> "Edge"` — so the generator never emits impossible cases. Keep invalid-input cases in a separate negative model, so one invalid value per test isn't masked by another.

### 4. Pick the interaction strength

Default to 2-way (pairwise). Raise to 3-way for safety-, money-, or security-critical parameters, or use mixed strength (sub-models) to raise it only for the risky subset.

### 5. Generate the suite with a tool

Use PICT, NIST ACTS, AllPairs, or a library (`allpairspy`, `pict` bindings). Don't hand-craft covering arrays — they are easy to get wrong and hard to update when a value is added.

### 6. Assign expected results before running

For each row, state the expected outcome from the requirements, not from running the code. A row without an oracle is not a test.

### 7. Add the cases the generator doesn't know about

Seed known-critical combinations (the production configuration, last incident's combination) and add single-value boundary tests. Pairwise complements boundary and negative testing; it does not replace them.

### 8. Keep the model in version control

Store the model file next to the tests and regenerate when parameters change, so coverage stays provable.

## Rules

- Partition first; a pairwise run over raw values is meaningless.
- Every impossible combination is a constraint, not a manually deleted row.
- Negative values go in their own model or get one invalid value per case.
- Expected results come from the spec, decided before execution.
- Raise strength for high-risk parameters instead of adding random cases.
- Regenerate from the model; never hand-edit the generated table.

## Examples

**Login:** Credentials {valid, invalid} × 2FA {on, off} × RememberMe {on, off} × PriorFailures {0, 2, 3} × Client {web, iOS, Android} = 72 exhaustive cases; a pairwise suite covers every pair in roughly 9–10 rows (the floor is 3 × 3 = 9, the two largest value sets). The rule "locked after 3 failures" sets the expected result to "locked" on every row with PriorFailures = 3, whatever the credentials.

**Config matrix:** A CLI with 8 flags of 3 values each has 6,561 combinations; a pairwise generator covers all pairs in a few dozen rows, which fits in CI.

**PICT model:**
```
OS:      Windows, macOS, Linux
Browser: Chrome, Firefox, Safari
Locale:  en-US, de-DE, ja-JP
IF [OS] <> "macOS" THEN [Browser] <> "Safari";
```

## Common Mistakes

- Using raw values (every age 0–120) instead of equivalence classes.
- Deleting impossible rows by hand, which silently drops pairs the generator thought it covered.
- Mixing several invalid values in one case — the first rejection hides the others.
- Treating pairwise as complete coverage and skipping boundary and negative tests.
- Generating cases without expected results, then "verifying" by eyeballing actual output.

## When NOT to Use

- Fewer than three parameters, or so few values that exhaustive testing is cheap — just test every combination.
- Logic driven by a sequence of actions rather than a combination of inputs — use state-transition or model-based testing.
- Properties that must hold for all inputs (round-trips, invariants) — use property-based testing.
