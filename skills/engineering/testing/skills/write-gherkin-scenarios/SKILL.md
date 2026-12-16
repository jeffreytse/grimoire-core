---
name: write-gherkin-scenarios
description: Use when writing or reviewing Given/When/Then feature files for Cucumber, SpecFlow, Reqnroll, Behave, Behat, or similar BDD tools — scenarios read like click-by-click scripts, step definitions multiply with near-duplicates, business stakeholders can't follow the features, or scenarios depend on each other.
source: Cucumber docs — "Gherkin Reference", "Writing better Gherkin", "BDD — Discovery, Formulation, Automation"; Dan North, "Introducing BDD" (2006); Gojko Adzic, "Specification by Example" (2011); Seb Rose & Gáspár Nagy, "The BDD Books — Formulation" (2021); LambdaTest/agent-skills cucumber-skill, specflow-skill, reqnroll-skill, behave-skill, behat-skill (MIT)
tags: [bdd, gherkin, cucumber, specification-by-example, acceptance-testing, living-documentation]
related: [write-user-story, apply-page-object-pattern, design-e2e-test-data-isolation, design-test-strategy, apply-test-behavior-not-implementation]
---

# Write Gherkin Scenarios

Write each scenario as a concrete, declarative example of one business rule in the domain's language — context in Given, a single action in When, observable outcome in Then — with thin, reusable step definitions that delegate to page objects or API clients.

## Why This Is Best Practice

**Adopted by:** BDD as introduced by Dan North and formalized by Cucumber's Discovery–Formulation–Automation practice, Adzic's *Specification by Example*, and Nagy & Rose's *BDD Books*; Gherkin is the shared format across Cucumber, SpecFlow/Reqnroll, Behave, and Behat.
**Impact:** Declarative scenarios stay valid when the UI changes and remain readable to product owners, so feature files work as living documentation; imperative, UI-level scenarios break with every redesign and stop being read.
**Why best:** Gherkin's value is shared understanding. Scripts disguised as Gherkin carry all the cost of a natural-language layer with none of the benefit.

Sources: Cucumber docs (Gherkin reference, better Gherkin, BDD practices); North (2006); Adzic (2011); Rose & Nagy (2021)

## Steps

### 1. Start from rules and examples

From the story, list the business rules; for each rule, collect concrete examples (often in an example-mapping session with product, dev, and QA). One scenario illustrates one rule.

### 2. Write declaratively, in domain language

Describe what the user achieves, not how they click: `When she pays with a saved card` rather than `When I click "#pay-btn"`. No selectors, URLs, or widget names in feature files.

### 3. Keep the Given–When–Then shape strict

- **Given**: the relevant context only (state, not actions through the UI).
- **When**: one event or action.
- **Then**: observable business outcome; avoid asserting on internals.
Several `When` steps usually mean the scenario covers more than one behavior.

### 4. Use concrete, meaningful data

Concrete values ("a basket worth £49.99") make rules unambiguous. Include only data that matters to the outcome; hide incidental detail in step implementations.

### 5. Use Scenario Outline for true variations

When the same rule applies to several input/output pairs, use `Scenario Outline` with an `Examples` table — and name the columns in business terms. Don't use outlines to cram unrelated cases together.

### 6. Use Background sparingly

Only for context shared by every scenario in the file and short enough to remember while reading. Long Backgrounds hide what each scenario depends on.

### 7. Keep step definitions thin and reusable

Steps translate language to calls on page objects, API clients, or domain helpers. Parameterize with cucumber expressions instead of near-duplicate steps. Share state via the framework's scenario context/DI, never static variables (they break parallel runs).

### 8. Keep scenarios independent

Each scenario sets up its own context via APIs or fixtures; no reliance on execution order. Use hooks for setup/teardown and failure screenshots.

### 9. Tag and organize

Tag by purpose (`@smoke`, `@wip`, domain areas) for selective runs. Organize feature files by business capability, not by screen.

## Rules

- One scenario, one business rule, one When.
- Declarative domain language; no UI mechanics in feature files.
- Given describes state, not a sequence of UI actions.
- Concrete data that matters; nothing incidental.
- Step definitions are thin and delegate to automation layers.
- Scenarios are independent and parallel-safe.

## Examples

**Before (imperative):**
```gherkin
Given I open "/login"
And I type "ann@example.com" into "#email"
And I click "Login"
And I click "Add to cart" on "Blue mug"
When I click "Checkout"
Then I should see "Free delivery"
```
**After (declarative):**
```gherkin
Rule: Orders of £50 or more get free delivery
  Scenario: Basket just over the threshold
    Given Ann's basket is worth £50.00
    When she checks out
    Then she is offered free delivery
```

**Step explosion:** 14 variants of "I add N items" steps collapsed into one cucumber-expression step `{int} {product} in the basket` backed by an API helper.

## Common Mistakes

- **Click-by-click scripts** in Gherkin.
- **Multiple When/Then pairs** in one scenario.
- **Giant Backgrounds** hiding preconditions.
- **Static shared state** between step classes.
- **Writing features after the code**, with no conversation — BDD reduced to test syntax.

## When NOT to Use

- Low-level unit behavior developers alone read — use plain unit tests (`write-unit-test`).
- Teams without business participation in examples — Gherkin adds cost without the shared-understanding benefit.
- Writing the user story itself — use `write-user-story`.
