---
name: design-theming-architecture
description: Use when one product or design system must support more than one theme — light and dark, multiple brands or white-label clients, high-contrast or forced-colors modes, density variants — and each new theme currently means editing component styles one by one.
source: W3C Design Tokens Community Group, "Design Tokens Format Module" (draft) — aliases and theming; Google, Material Design 3 "Design tokens" (reference, system, component tiers); W3C, "Media Queries Level 5" — prefers-color-scheme, prefers-contrast, forced-colors; W3C, WCAG 2.2 (1.4.3, 1.4.11); Nathan Curtis, "Tokens in Design Systems" (EightShapes, 2016); owl-listener/designer-skills theming-system (MIT)
tags: [theming, design-tokens, dark-mode, multi-brand, high-contrast, design-system, white-label]
related: [write-design-system-token, design-dark-mode-theme, audit-design-token-usage, apply-accessible-color, design-elevation-and-shadow-system, build-design-system-governance]
---

# Design Theming Architecture

Layer tokens so components reference only semantic roles, and each theme (mode, brand, contrast level, density) is just a different mapping of those roles to raw values — making a new theme a data change, not a component rewrite.

## Why This Is Best Practice

**Adopted by:** Material Design 3 uses reference → system → component token tiers for dynamic color and dark theme; Salesforce Lightning, IBM Carbon, and Adobe Spectrum ship multiple themes from one component set via token aliasing; the W3C Design Tokens format standardizes aliasing for this purpose.
**Impact:** When components use raw colors, every new theme multiplies maintenance and misses components, producing unreadable text and broken states in the new theme. With a semantic layer, themes stay consistent and accessibility can be verified per theme in one place.
**Why best:** Separating "what this color means" from "what value it has" is the only structure that scales across modes, brands, and user preferences simultaneously.

Sources: W3C DTCG draft; Material Design 3 tokens; Media Queries Level 5; WCAG 2.2; Curtis (2016)

## Steps

### 1. Identify theme axes

List independent dimensions: color mode (light/dark), brand (A/B/white-label), contrast (standard/high), density (comfortable/compact). Each axis is one switch; themes are combinations.

### 2. Build three token tiers

- **Primitive/reference** — raw palettes and scales: `blue-600`, `space-4`. No meaning.
- **Semantic/system** — roles: `color-surface`, `color-text-primary`, `color-action-primary`, `color-border-subtle`, `color-feedback-danger`.
- **Component** (optional) — `button-primary-bg` aliasing semantic tokens, for per-component overrides.

### 3. Map each axis at the semantic tier

Each theme is a file mapping semantic tokens to primitives: in dark, `color-surface` → `gray-900`; for brand B, `color-action-primary` → `green-600`. Components never change.

### 4. Decide what each axis may change

Brands may change hue, typeface, radius; they usually may not change spacing scale or semantic feedback colors (red still means danger). Write these limits down to prevent brand themes from breaking usability.

### 5. Verify contrast per theme

Check every text/background and UI-component pair in every theme combination against WCAG 1.4.3 (text, 4.5:1 normal) and 1.4.11 (non-text, 3:1). Automate this in the token build.

### 6. Respect user preferences

Default the color mode to `prefers-color-scheme`, offer a manual override, support `prefers-contrast: more` with a high-contrast mapping, and under `forced-colors: active` use system colors and keep borders/focus indicators visible.

### 7. Deliver themes at runtime

Output tokens as CSS custom properties (or platform equivalents) scoped by a theme attribute/class, so switching is a variable swap with no rebuild.

## Rules

- Components reference semantic or component tokens only.
- A new theme adds mappings, never component code.
- Semantic meaning (danger, success) is stable across brands.
- Contrast is validated for every theme combination.
- User OS preferences are the default; manual choice overrides.

## Examples

**White-label:** Three clients need their brand colors. Each client theme overrides about a dozen semantic color tokens and the font family; component library untouched; contrast check fails one client's primary on white, so their `color-action-primary` maps to a darker step.

**High contrast:** A `contrast-high` mapping thickens `border-width-default`, raises border colors to full contrast, and removes subtle surface tints — enabled automatically by `prefers-contrast: more`.

## Common Mistakes

- **Components referencing primitives**, so themes don't reach them.
- **Themes as forked stylesheets** that drift.
- **Brand themes overriding semantic feedback colors.**
- **Checking contrast only in light mode.**
- **Ignoring forced-colors**, where custom backgrounds and box-shadow focus rings disappear.

## When NOT to Use

- Designing the dark palette's actual values and elevation — use `design-dark-mode-theme`.
- Naming and documenting individual tokens — use `write-design-system-token`.
- A single-theme site with no plans for more — a simple token set is enough.
