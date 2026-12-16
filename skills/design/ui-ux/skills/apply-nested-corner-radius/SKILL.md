---
name: apply-nested-corner-radius
description: Use when a rounded element sits inside another rounded element — a button or image inside a card, a card inside a panel, a thumb inside a toggle, a field inside a search bar — and the corners look uneven or "off" because both shapes use the same radius, leaving a thick gap at the corners and a thin one along the edges.
source: Parallel (offset) curve geometry — the offset of a circular arc of radius r by distance d is a concentric arc of radius r − d; Apple Human Interface Guidelines and WWDC 2025 "Meet Liquid Glass" / SwiftUI ConcentricRectangle (concentric corners); Tailwind CSS border-radius scale; elayadesign/ai-design-skills landing-page-design and figma-designer skills (MIT)
tags: [corner-radius, visual-design, design-tokens, ui-polish, concentric-shapes, spacing]
related: [design-spacing-and-layout-scale, write-design-system-token, apply-gestalt-principles, review-ui-before-delivery, design-component-state-matrix]
---

# Apply Nested Corner Radius

Make nested rounded shapes concentric: set the inner radius to the outer radius minus the gap between them, snap the result to the radius scale, and drop the rounding when the result is too small to read as a curve.

## Why This Is Best Practice

**Adopted by:** Apple builds concentric corners into its platform design language and SwiftUI (`ConcentricRectangle`, introduced with Liquid Glass at WWDC 2025) so controls nest evenly inside windows and sheets; hardware design uses the same rule for screens inside device bezels. Design-system teams state the rule in their radius guidance, and design tools expose per-corner radius variables so it can be bound to tokens.
**Impact:** When the inner and outer radius are equal, the gap at each corner is visibly wider than along the straight edges (for r = 16 and d = 8, the corner gap grows from 8 to about 14.6 along the diagonal). The eye reads this as misalignment even when spacing tokens are correct, which makes otherwise tidy layouts look slightly amateur.
**Why best:** The alternatives — one radius everywhere, or eyeballing each child — either break concentricity or drift per screen. The offset-curve rule is exact geometry, needs one subtraction, and composes with a token scale.

Sources: offset-curve geometry; Apple HIG and WWDC 2025 Liquid Glass sessions; Tailwind CSS radius scale; elayadesign/ai-design-skills (MIT)

## Steps

### 1. Find nested rounded pairs

Cards with rounded media or buttons, panels with cards, inputs with inner buttons, segmented controls, toggles, avatars in rounded tiles, modals with rounded footers.

### 2. Measure outer radius and gap

Gap = the distance from the outer shape's edge to the inner shape's edge (usually the container's padding). Measure each side; the rule applies cleanly when the gap is equal on the sides that share the corner.

### 3. Compute the inner radius

```
inner radius = outer radius − gap
```
Example: card `rounded-2xl` (16px) with 8px padding → inner element 8px (`rounded-lg`).

### 4. Apply the thresholds

- Result ≤ 2px → don't derive a radius: make a corner-hugging inner shape square, or let an element that doesn't sit in the corner keep its own component radius; a tiny radius reads as an error.
- Gap ≥ about 32px → the shapes no longer read as nested; choose the inner radius from the component's own role instead.

### 5. Snap to the scale and bind

Snap to the nearest radius token (0, 2, 4, 6, 8, 12, 16, 24, full) and bind it as a variable or token, not a typed number, so a change to the outer radius can be recomputed.

### 6. Handle pills and circles

A pill (`full`) outer shape needs a pill inner shape; a circle inside a circle stays a circle. The subtraction rule is for fixed radii.

## Rules

- Inner radius = outer radius − gap, for every nested rounded pair with a small gap.
- No radius below ~2px; go square instead.
- Snap results to the radius scale and bind them to tokens.
- Recompute when padding or outer radius changes.
- Equal gaps on the sides that meet at a corner.

## Examples

**Pricing card:** Card radius 24px, padding 16px, inner "Most popular" panel radius was 24px and looked bulged at the corners. Recomputed to 8px (`radius/8`); the panel now tracks the card's curve evenly.

**Search bar:** Pill-shaped field (full) with a 4px inset button: button also full, so the ends stay concentric.

**Modal footer:** Modal radius 12px, footer buttons inset 16px → 12 − 16 < 2, so buttons use their own standard radius instead of a derived one.

## Common Mistakes

- **Same radius on parent and child.**
- **Ignoring padding changes** after a density update.
- **Applying the rule across large gaps** where shapes aren't perceived as nested.
- **Odd radii like 3px or 5px** off the scale.
- **Uneven padding** around a corner, which no radius can fix.

## When NOT to Use

- Elements that aren't visually nested (a button floating far inside a large section).
- Square or sharp-cornered design languages.
- Choosing the overall radius scale — use `write-design-system-token`.
