---
name: apply-automated-accessibility-testing
description: Use when adding accessibility checks to unit, component, or end-to-end test suites and CI so WCAG regressions are caught on every change — accessibility is only checked in occasional manual audits, axe or Lighthouse runs exist but never fail the build, or nobody knows which pages and states are scanned.
source: W3C, "Web Content Accessibility Guidelines (WCAG) 2.2" (2023); W3C, "Accessibility Conformance Testing (ACT) Rules"; Deque, axe-core documentation and rule descriptions; Playwright docs — "Accessibility testing"; GOV.UK Service Manual — "Testing for accessibility"; LambdaTest/agent-skills accessibility-skill (MIT)
tags: [accessibility, a11y, wcag, axe-core, automated-testing, ci-quality-gates]
related: [audit-accessibility, design-accessibility-standards, apply-keyboard-accessibility, design-visual-regression-testing, design-test-strategy]
---

# Apply Automated Accessibility Testing

Run a rules engine such as axe-core against the real rendered states of components and pages inside the existing test suites, gate CI on new violations at the chosen WCAG level, and pair it with targeted keyboard and screen-reader checks for what automation cannot judge.

## Why This Is Best Practice

**Adopted by:** W3C's ACT Rules standardize automated checks; axe-core is the engine behind many browser and CI tools; Playwright, Cypress, Storybook and Jest all have documented axe integrations; GOV.UK requires automated checks plus manual testing for public services.
**Impact:** Automated rules reliably catch a meaningful share of common WCAG failures — missing labels, insufficient contrast, invalid ARIA, missing alt text — at the moment they're introduced, when they're cheapest to fix.
**Why best:** Periodic manual audits find the same regressions repeatedly after they ship. Running checks per change keeps the baseline from eroding, while manual testing is reserved for judgments automation can't make (meaningful alt text, logical focus order, screen-reader experience).

Sources: W3C WCAG 2.2; W3C ACT Rules; Deque axe-core docs; Playwright accessibility testing docs; GOV.UK Service Manual

## Steps

### 1. Pick the conformance target and rule set

Usually WCAG 2.1 or 2.2 AA. Configure the engine's tags to that level; decide whether best-practice rules are blocking or advisory.

### 2. Scan at component level

Run axe against each component story/state in Storybook or component tests (default, error, disabled, expanded, dark mode). This pinpoints the offending component and runs fast.

### 3. Scan key pages and states in E2E

In existing E2E flows, scan after the page reaches a ready state and again after interactions that reveal content: open modals, menus, validation errors, toasts. A scan of the initial load alone misses most dynamic UI.

### 4. Gate CI on new violations

Fail the build on violations at the target level. For a legacy app with many existing issues, record a baseline of known violations (by rule and target) and fail only on new ones — while tracking the baseline down over time. Never silently disable a rule.

### 5. Make failures actionable

Report rule ID, impact, the failing element selector, and the help link. Attach to the PR so the author sees exactly what to fix.

### 6. Add scripted keyboard checks

Automate the checks rules engines skip: tab through key flows asserting focus order and visible focus, Escape closes dialogs, focus returns to the trigger, no keyboard traps.

### 7. Schedule manual and assistive-technology testing

Before major releases and for new complex widgets: screen reader (NVDA/JAWS/VoiceOver) walkthroughs, zoom to 200%/400% reflow, and content checks (alt text quality, heading structure, link purpose). Use `audit-accessibility` for full audits.

### 8. Report coverage honestly

State which pages, states, and WCAG level are automatically scanned, and that a clean scan is not a conformance claim.

## Rules

- Scan rendered states, including dynamically revealed UI.
- CI fails on new violations at the target WCAG level.
- Baselines of known issues shrink over time; rules are never quietly disabled.
- Keyboard behavior is tested explicitly.
- A clean automated scan is never reported as full WCAG conformance.

## Examples

**Design system:** axe runs on every Storybook story in CI. A new combobox story failed `aria-required-children` and contrast on its placeholder; fixed before any product team consumed it.

**Legacy web app:** First scan found 300 violations. Baseline recorded per rule and page; CI blocks new ones. Team fixed the top rules (labels, contrast) first; baseline halved in a quarter, and no new violations shipped.

## Common Mistakes

- **Scanning only the initial page load** — modals and errors unscanned.
- **Reports nobody reads** — scans that never fail the build.
- **Disabling rules to get green.**
- **Treating zero violations as "accessible".**
- **No keyboard or screen-reader testing at all.**

## When NOT to Use

- Formal WCAG conformance audits or VPAT preparation — use `audit-accessibility`.
- Defining the organization's accessibility standard — use `design-accessibility-standards`.
