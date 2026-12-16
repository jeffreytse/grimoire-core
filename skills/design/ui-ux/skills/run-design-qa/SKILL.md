---
name: run-design-qa
description: Use when a feature has been built from designs and is about to ship — designers say "it doesn't look like the mock," spacing, type, states, or responsive behavior differ from spec, and nobody has systematically compared the implementation to the design before release.
source: W3C, "Web Content Accessibility Guidelines (WCAG) 2.2" (2023); Apple, "Human Interface Guidelines"; Google, "Material Design 3"; Storybook / Chromatic visual testing documentation (visual regression practice); Jakob Nielsen, "10 Usability Heuristics for User Interface Design" (1994; consistency and standards); owl-listener/designer-skills design-qa-checklist (MIT)
tags: [design-qa, implementation-fidelity, design-handoff, visual-regression, ui-quality, design-engineering-collaboration]
related: [review-ui-before-delivery, design-component-state-matrix, audit-design-token-usage, audit-accessibility, design-icon-system]
---

# Run Design QA

Compare the built feature against the design specification in a structured pass — tokens, layout, typography, states, content, responsiveness, motion, and accessibility — and file each mismatch with expected vs actual, severity, and owner before release.

## Why This Is Best Practice

**Adopted by:** Product teams at companies with design systems commonly include a design-review or design-QA step in the definition of done; visual regression testing (Storybook/Chromatic, Percy) automates part of it for component libraries.
**Impact:** Small implementation drift — off-scale spacing, missing hover and focus states, truncated real content — accumulates into an inconsistent product and design debt. Catching it before release is far cheaper than a later cleanup project.
**Why best:** Ad-hoc "looks fine" reviews miss states and breakpoints that aren't on screen. A checklist pass by the designer, in the real build with real data, finds what mock comparisons and unit tests cannot.

Sources: WCAG 2.2; Apple HIG; Material Design 3; Storybook/Chromatic docs; Nielsen (1994)

## Steps

### 1. Agree on the reference

The approved design version and spec (with states and breakpoints). If designs changed during build, reconcile first so QA isn't arguing with an outdated mock.

### 2. Get a realistic build

Staging or preview environment with production-like data: long names, empty lists, many items, slow network, different locales.

### 3. Check by category

- **Tokens** — colors, spacing, radius, shadows from the system, no hard-coded near-misses.
- **Layout** — alignment, grid, spacing rhythm, max widths.
- **Typography** — sizes, weights, line heights, truncation and wrapping with real content.
- **States** — default, hover, focus, active, disabled, loading, empty, error, success.
- **Responsive** — each breakpoint plus in-between widths; orientation on mobile.
- **Content** — final copy, not placeholder; icons and images correct.
- **Motion** — durations and easing per spec; reduced-motion respected.
- **Accessibility** — keyboard order and visible focus, contrast, labels, screen reader names, touch target sizes.
- **Themes** — dark mode or other themes if supported.

### 4. Log each finding

Screenshot (expected vs actual), location, steps, severity: **blocker** (broken or inaccessible), **major** (visible inconsistency users will notice), **minor** (polish). Assign an owner.

### 5. Triage with engineering

Agree which ship-blockers must be fixed now and which become tickets. Some differences reveal the design was wrong or impractical — update the spec rather than forcing the build.

### 6. Verify fixes and automate

Re-check fixed items. For shared components, add visual regression snapshots and lint rules so the same drift can't recur.

## Rules

- QA the real build with real content, not the mock.
- Every interactive element is checked in all its states.
- Every finding has expected, actual, severity, and owner.
- Accessibility issues are never "minor polish."
- Fix the system component, not just the instance.

## Examples

**Missed states:** The new filter chips match the mock exactly in default state, but QA finds no focus indicator, a disabled style that's illegible in dark mode, and labels truncated in German. Two blockers, one major.

**Spec corrected:** The design specified a 4px gap that collides with the platform's minimum touch target. Designer updates the spec to 8px; no engineering fight.

## Common Mistakes

- **Comparing static screenshots only**, missing states and breakpoints.
- **QA at the end of the release**, when fixes can't fit.
- **Pixel-perfection over intent**, arguing 1px differences while missing focus states.
- **Vague tickets** ("make it look like the design").
- **Fixing instances** instead of the shared component.

## When NOT to Use

- A final cross-cutting pre-ship pass on any UI without a reference design — use `review-ui-before-delivery`.
- A full WCAG conformance audit — use `audit-accessibility`.
