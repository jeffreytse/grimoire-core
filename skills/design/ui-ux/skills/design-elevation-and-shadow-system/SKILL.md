---
name: design-elevation-and-shadow-system
description: Use when an interface uses shadows inconsistently — every card with the same generic grey drop shadow, shadows pointing in different directions, heavy black shadows on colored backgrounds, borders plus shadows on everything — or when dark mode shadows disappear, and you need elevation that actually communicates which surfaces are above others.
source: Material Design 3 — Elevation (tonal and shadow elevation levels); Apple Human Interface Guidelines — Materials and depth; Josh W. Comeau, "Designing Beautiful Shadows in CSS" (2021); Steve Schoger & Adam Wathan, "Refactoring UI" (2018); W3C CSS Backgrounds and Borders — box-shadow; elayadesign/redesign-skill (MIT), adapted from Leonxlnx/taste-skill (MIT)
tags: [elevation, shadows, depth, visual-hierarchy, design-tokens, dark-mode]
related: [design-visual-hierarchy, design-dark-mode-theme, write-design-system-token, design-color-system, apply-gestalt-principles]
---

# Design Elevation and Shadow System

Define a small set of elevation levels by meaning (base, raised, overlay, modal), give each a token with consistent light direction and background-tinted, layered shadows, use tonal surfaces instead of shadows in dark mode, and apply elevation only where layering communicates something.

## Why This Is Best Practice

**Adopted by:** Material Design defines fixed elevation levels with matching shadows and tonal surface colors; Apple uses materials and depth to separate layers; design systems ship shadow tokens (`shadow-sm` … `shadow-xl`). Refactoring UI and Comeau popularized layered, tinted shadows with a single light source.
**Impact:** Elevation tells users what floats above what — menus over content, dialogs over pages. When every card has the same shadow, nothing stands out; inconsistent light directions and pure-black shadows look muddy and cheap. A small token set makes depth meaningful and consistent across teams.
**Why best:** The alternatives — ad hoc `box-shadow` values per component, or shadows on everything — create visual noise and contradictory depth cues. Meaning-based levels with consistent rendering keep hierarchy legible.

Sources: Material Design 3 Elevation; Apple HIG; Comeau (2021); Schoger & Wathan (2018); elayadesign/redesign-skill (MIT)

## Steps

### 1. Define levels by role

| Level | Use |
|-------|-----|
| 0 Base | Page, sections, most cards (no shadow; separate with spacing or tone) |
| 1 Raised | Interactive cards, sticky headers |
| 2 Overlay | Dropdowns, popovers, toasts |
| 3 Modal | Dialogs, drawers |

### 2. Fix one light source

Light from above (slightly offset): every shadow has positive y offset, same x direction.

### 3. Build layered, tinted shadows

Stack 2–3 shadows (tight + soft) per level; increase offset and blur with level; tint shadow color toward the background hue (e.g., `hsl(220 40% 20% / 0.12)`) instead of pure black.

### 4. Handle dark mode

Shadows barely show on dark backgrounds; express elevation with lighter surface tones per level (and optional subtle borders), as in Material tonal elevation.

### 5. Tokenize and apply sparingly

`elevation-0..3` tokens; most surfaces stay at 0. Choose border or shadow for a card, not both by default; raise elevation on hover only for draggable or clickable cards.

### 6. Pair elevation with z-order

Higher elevation must also stack above lower (`design-z-index-scale`).

## Rules

- Elevation levels by meaning, few in number.
- One light direction everywhere.
- Tinted, layered shadows; no pure-black heavy shadows.
- Tonal elevation in dark mode.
- Not every card needs a shadow.

## Examples

**Dashboard:** 14 different `box-shadow` values replaced by four tokens; cards moved to level 0 with background tone separation, menus to level 2, dialogs to level 3. Dark mode uses surfaces `#181818`, `#1F1F1F`, `#272727` for levels 0–2. The UI looks calmer and menus clearly float.

## Common Mistakes

- **Same generic shadow on every card.**
- **Shadows in different directions.**
- **Black shadows on colored backgrounds.**
- **Border plus shadow plus background** on every card.
- **Relying on shadows in dark mode.**

## When NOT to Use

- Flat design languages that deliberately avoid depth (use tone and borders).
- Choosing brand colors — use `design-color-system`.
