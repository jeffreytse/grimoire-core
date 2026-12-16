---
name: design-visual-regression-testing
description: Use when CSS, layout, theme, or component-library changes keep breaking UI appearance without any functional test failing, or when introducing screenshot comparison (Playwright toHaveScreenshot, Storybook-based tools, Percy, Applitools, SmartUI) and the team worries about noisy diffs and baseline churn.
source: Playwright docs — "Visual comparisons"; Storybook docs — "Visual tests"; Martin Fowler / Ham Vocke, "The Practical Test Pyramid" (2018); LambdaTest/agent-skills smartui-skill, percy-migration-skill, applitools-migration-skill (MIT)
tags: [visual-regression, screenshot-testing, ui-testing, baselines, storybook, frontend-testing]
related: [design-test-pyramid, design-component, design-e2e-test-data-isolation, apply-automated-accessibility-testing, fix-flaky-test]
---

# Design Visual Regression Testing

Snapshot stable, deterministic UI states — preferably at component level — compare them against reviewed baselines in a fixed rendering environment, mask what legitimately changes, and treat every diff as a review decision rather than an automatic failure.

## Why This Is Best Practice

**Adopted by:** Playwright ships built-in screenshot assertions; Storybook's testing guidance includes visual tests per component story; dedicated services (Percy, Chromatic, Applitools, SmartUI) are widely used for review-based visual approval.
**Impact:** Functional assertions check that a button exists and is clickable, not that it is visible, aligned, and the right color; visual regression catches the CSS cascade and layout breakage that otherwise reaches users.
**Why best:** Manual visual QA is slow and inconsistent; naïve pixel comparison is noisy. Deterministic states, a pinned environment, targeted masking, and a review workflow make visual tests trustworthy.

Sources: Playwright visual comparisons docs; Storybook visual testing docs; Vocke, "The Practical Test Pyramid" (2018)

## Steps

### 1. Choose the level

Component-level snapshots (each story/state in isolation) are fast, stable, and pinpoint the change. Add a small number of full-page snapshots for key templates and flows. Don't screenshot every E2E step.

### 2. Enumerate states deliberately

Per component: default, hover/focus, disabled, loading, empty, error, long text, RTL, dark mode — the states most likely to regress. Name snapshots stably; the name is the baseline key.

### 3. Make rendering deterministic

Fixed data (seeded fixtures), frozen clock, disabled animations and caret blink, web fonts loaded before capture, fixed viewport and device scale factor, and the page's own readiness signal awaited.

### 4. Pin the rendering environment

Fonts and anti-aliasing differ across OSes and browser versions. Generate and compare baselines in the same container image or the same cloud renderer, never "my laptop vs CI".

### 5. Mask or ignore dynamic regions

Timestamps, ads, avatars, randomized content, live counters: mask them or ignore those elements. Prefer masking specific regions over raising the global tolerance.

### 6. Set thresholds conservatively

Allow a small per-pixel/anti-aliasing tolerance; avoid large global thresholds that would hide a real one-pixel border regression. Some tools offer layout-only or structure-aware comparison for pages whose content legitimately varies.

### 7. Choose browsers and viewports by risk

Cover the breakpoints your design has (mobile, tablet, desktop) and the engines your users use. Each added browser × viewport multiplies snapshots and review effort.

### 8. Review diffs as a workflow

Diffs block the PR until a human approves or rejects them; approved images become the new baseline on merge. The author shouldn't be the only reviewer for design-system changes.

### 9. Keep baselines healthy

Baselines live with the code (or in the service keyed to branches). Never bulk-accept diffs to get green; investigate unexpected diffs like failing tests.

## Rules

- Snapshot states, not journeys; component level first.
- Deterministic data, time, fonts, and animations.
- Baselines generated in the same environment that compares them.
- Mask dynamic regions instead of raising global thresholds.
- Every diff is a review decision, not auto-accepted.

## Examples

**Design-system button refactor:** Component-level snapshots across 9 states × light/dark caught a focus-ring regression in the disabled-focused state that no functional test noticed. Reviewer rejected; fixed before merge.

**Noisy full-page snapshots:** Diffs on every run from a relative timestamp and a carousel. Froze the clock, paused the carousel, masked the ad slot, and moved baseline generation into the CI container; false diffs disappeared.

## Common Mistakes

- **Baselines from a developer machine** compared on Linux CI.
- **Huge global tolerance** to quiet flakiness.
- **Screenshotting every E2E step** — slow, unreviewable.
- **Bulk-approving diffs.**
- **Capturing before fonts or data load.**

## When NOT to Use

- Behavior verification — use functional tests (`design-test-pyramid`).
- Accessibility checks — use `apply-automated-accessibility-testing`.
- Canvas/WebGL output with nondeterministic rendering — needs domain-specific comparison.
