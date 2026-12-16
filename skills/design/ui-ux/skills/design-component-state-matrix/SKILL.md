---
name: design-component-state-matrix
description: Use when designing or building a UI component — button, input, card, tab, toggle, list row — and only its default look is specified, so hover, focus, pressed, selected, disabled, read-only, loading, and error states are invented inconsistently during implementation or missing in dark mode.
source: Material Design 3 — States (state layers for hover, focus, pressed, dragged, disabled); Apple Human Interface Guidelines — Buttons and controls; W3C WCAG 2.2 SC 1.4.11, 2.4.7, 2.4.11, 2.4.13; Brad Frost, "Atomic Design" (2016); ui-ux-pro-max-skill (nextlevelbuilder), MIT
tags: [component-states, interaction-states, design-systems, focus-states, disabled-states, ui-components]
related: [design-component, write-design-system-token, design-button-hierarchy, design-loading-states, design-dark-mode-theme]
---

# Design Component State Matrix

For each component, specify a matrix of variants × states — default, hover, focus-visible, pressed, selected, disabled, read-only, loading, error — in both light and dark themes, using state tokens so every state is distinct, accessible, and layout-stable.

## Why This Is Best Practice

**Adopted by:** Material Design 3 defines state layers with fixed opacities for hover, focus, pressed, and dragged; design systems (Carbon, Polaris, Atlassian) document every component's states. Storybook and design-tool variants are commonly used to enumerate states. WCAG 2.2 requires visible focus, focus not obscured, and 3:1 contrast for state indicators.
**Impact:** Missing states are a frequent source of design-implementation gaps and accessibility failures — removed focus rings, disabled-looking enabled buttons, no feedback on press. Defining states once in tokens prevents each engineer inventing their own and keeps light/dark parity.
**Why best:** The alternatives — specifying only the default, or leaving states to engineering — produce inconsistent, inaccessible components. A matrix makes states explicit, reviewable, and testable.

Sources: Material Design 3 States; Apple HIG; WCAG 2.2; Frost, *Atomic Design* (2016); nextlevelbuilder/ui-ux-pro-max-skill design-system states-and-variants reference

## Steps

### 1. List variants

Size (sm/md/lg), emphasis (primary/secondary/tertiary/destructive), and shape options.

### 2. List applicable states

| State | Typical treatment |
|-------|-------------------|
| Hover (pointer) | State layer ~8% |
| Focus-visible | 2–3px ring, ≥3:1 contrast, offset, not obscured |
| Pressed | State layer ~10–12% or subtle scale, no layout shift |
| Selected / checked | Fill or indicator plus non-color cue |
| Disabled | Reduced emphasis (≈38–50% opacity), no interaction, `disabled` semantics |
| Read-only | Readable, focusable, visibly different from disabled |
| Loading | Spinner/progress, prevent double submit, keep width |
| Error | Error color + icon + message |

### 3. Build the matrix

Rows = variants, columns = states, for light and dark themes. Fill every cell or mark "N/A" with a reason.

### 4. Encode with state tokens

`--state-hover-opacity`, `--focus-ring`, `--color-disabled-*` — not per-component hex values.

### 5. Check accessibility and stability

Focus ring visible on all backgrounds; state changes ≥3:1 against adjacent states where they convey meaning; no state changes element size.

### 6. Implement and test each cell

Storybook stories or snapshots per state; keyboard and screen-reader checks.

## Rules

- No component ships with only a default state.
- Focus is always visible; never `outline: none` without a replacement.
- States never shift layout.
- Disabled ≠ read-only.
- Light and dark states designed together.
- States come from tokens.

## Examples

**Button component:** 4 emphasis variants × 3 sizes × 8 states × 2 themes. The matrix reveals the destructive button had no focus ring in dark mode and the loading state changed width. Fixes: shared focus-ring token with dark value, fixed min-width during loading.

## Common Mistakes

- **Removing focus outlines** for aesthetics.
- **Hover-only feedback** (nothing on touch).
- **Disabled buttons without explanation.**
- **Color-only selected states.**
- **Size-changing pressed states.**

## When NOT to Use

- Component API and composition — use `design-component`.
- Choosing which button is primary — use `design-button-hierarchy`.
- Page-level loading patterns — use `design-loading-states`.
