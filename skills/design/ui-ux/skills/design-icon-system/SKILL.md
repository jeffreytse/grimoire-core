---
name: design-icon-system
description: Use when choosing, drawing, or auditing icons for a product — when icons come from mixed sets, emojis stand in for system icons, sizes and stroke widths vary, filled and outline styles mix at the same level, or icon-only controls lack labels and contrast.
source: Apple Human Interface Guidelines — SF Symbols and Icons; Material Design 3 — Icons and Material Symbols; Nielsen Norman Group, "Icon Usability" (2014); W3C WCAG 2.2 SC 1.1.1, 1.4.11, 4.1.2; ui-ux-pro-max-skill (nextlevelbuilder), MIT
tags: [icons, iconography, svg, visual-consistency, accessibility, design-systems]
related: [apply-text-alternatives, design-visual-style-direction, write-design-system-token, design-touch-interactions, apply-accessible-color]
---

# Design Icon System

Use one vector icon family with a fixed grid, stroke, and style rules; define icon sizes as tokens; pair icons with labels where meaning isn't universal; give icon-only controls accessible names, adequate contrast, and full-size touch targets.

## Why This Is Best Practice

**Adopted by:** Apple's SF Symbols and Google's Material Symbols provide single, grid-based icon families aligned to system type; open-source sets (Lucide, Heroicons, Phosphor) are widely used for the same consistency. Design systems define icon size and stroke tokens.
**Impact:** NN/g's icon usability research found only a few icons (home, print, search, magnifier) are universally recognized; most need text labels to be understood. Emojis render differently across platforms, can't be themed, and are announced oddly by screen readers. WCAG requires meaningful non-text UI graphics to have 3:1 contrast and accessible names.
**Why best:** The alternatives — mixing sets, using emojis, or icon-only controls — produce visual noise and ambiguity. A single system with labeling rules is consistent and understandable.

Sources: Apple SF Symbols; Material Symbols; Harley, NN/g "Icon Usability" (2014); WCAG 2.2; nextlevelbuilder/ui-ux-pro-max-skill pro-rules (Icons & Visual Elements)

## Steps

### 1. Choose one family

Pick a vector set (SVG or platform symbols) matching the visual style. Never use emojis as structural icons; never use raster icons for UI.

### 2. Fix the grid and style rules

Viewbox (e.g., 24×24), stroke width (e.g., 1.5 or 2px), corner style, and one style per hierarchy level (e.g., outline for inactive tabs, filled for active).

### 3. Define size tokens

`icon-sm` 16, `icon-md` 20–24, `icon-lg` 32; align to text baseline with consistent padding.

### 4. Decide labeling

Label icons in navigation and any non-universal action. Icon-only allowed for universally known actions and dense toolbars — with tooltips and accessible names.

### 5. Make them accessible

Decorative icons next to text: hidden from assistive tech. Meaningful standalone icons: text alternative. Icon buttons: accessible name. Contrast ≥3:1 for meaningful icons; ≥44pt/48dp tap area.

### 6. Use official brand logos correctly

Third-party logos from official sources, unaltered, with clear space.

## Rules

- One icon family; no emojis as UI icons.
- Fixed grid, stroke, and size tokens.
- One fill style per hierarchy level.
- Label non-obvious icons.
- Every icon-only control has an accessible name.
- Meaningful icons ≥3:1 contrast.

## Examples

**Admin console audit:** Found 4 icon sets, emoji status markers, and sizes from 14 to 28px. Fix: adopt Lucide at 20px with 1.5px stroke, replace emojis with status icons plus text labels, add `aria-label` to 23 icon buttons, and add tooltips in the toolbar.

## Common Mistakes

- **Emoji as icons** (⚙️ for settings).
- **Mixed families and strokes.**
- **Mystery-meat navigation:** unlabeled icons.
- **Small hit areas** around small icons.
- **Recolored or distorted brand logos.**

## When NOT to Use

- App store / launcher icon design — follow platform app-icon guidelines.
- Logo design — use `design-logo-system`.
- Alt text writing in general — use `apply-text-alternatives`.
