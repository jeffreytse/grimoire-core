---
name: apply-optical-alignment
description: Use when an interface is mathematically aligned but looks off — a play triangle that seems pushed left in its circle, an icon that sits low next to its label, text that looks too high in a button, round icons that look smaller than square ones, or a section whose equal top and bottom padding looks unbalanced.
source: Ellen Lupton, "Thinking with Type" (2nd ed., 2010); Robert Bringhurst, "The Elements of Typographic Style" (4th ed., 2012) — overshoot and optical sizing; Apple Human Interface Guidelines — SF Symbols alignment with text (cap height and baseline); Material Design icon keylines and optical size; elayadesign/redesign-skill (MIT)
tags: [optical-alignment, visual-design, icons, typography, ui-polish, spacing]
related: [design-icon-system, apply-gestalt-principles, design-spacing-and-layout-scale, apply-nested-corner-radius, design-visual-hierarchy]
---

# Apply Optical Alignment

Align and size elements by how they look, not by their bounding boxes: center shapes by visual mass, align icons to text cap height, compensate round and pointed shapes, and adjust padding where letterforms or content leave uneven visual space — in small, deliberate offsets.

## Why This Is Best Practice

**Adopted by:** Type designers overshoot round letters (O, C) beyond the baseline and cap height so they look the same size as flat ones; icon systems (Material keylines, Apple SF Symbols) size circles larger than squares and align symbols to text cap height and baseline. Lupton and Bringhurst teach optical adjustment as basic typographic craft.
**Impact:** Bounding boxes include empty space — a triangle's mass sits toward its base, a cap-height label leaves room for descenders below — so geometric centering looks wrong. Small corrections (1–2px or a few percent) remove the "something is off" impression users notice even when they can't name it.
**Why best:** The alternatives — trust the box model, or nudge by eye everywhere without rules — leave visible imbalance or create inconsistent hacks. Known correction patterns applied consistently fix the common cases.

Sources: Lupton (2010); Bringhurst (2012); Apple HIG SF Symbols; Material Design icon grids; elayadesign/redesign-skill (MIT)

## Steps

### 1. Look at the rendered result at 1× and 2×

Squint or blur; check high-traffic elements first: buttons, icon+label pairs, avatars, media controls, hero blocks.

### 2. Center by visual mass

Play triangles: shift right by about 5–10% of the triangle width. Asymmetric icons (arrows, chevrons) may need a 1px nudge toward their pointed side.

### 3. Align icons to text, not to line boxes

Center icons on the x-height or cap height of the adjacent label (or align to baseline for inline icons); size icons to the text (≈ 1–1.25× cap height for inline). Use `vertical-align`/flex alignment, then a `translateY` of 1px if needed.

### 4. Compensate shapes

Circles and pointed shapes look smaller than squares at the same box size — scale them slightly up (icon keylines do this already; match them for custom shapes).

### 5. Balance padding

Text in buttons often looks high because of descender space — adjust with line-height/trim or a 1px padding shift. Sections often need slightly more bottom than top padding to look centered. Use `text-box-trim` where supported to trim leading.

### 6. Encode corrections

Put corrections in components (icon button, media button) with comments, not scattered one-offs.

## Rules

- Judge alignment on rendered output.
- Corrections are small (usually 1–2px or a few percent).
- Align icons to text metrics.
- Encode corrections in shared components.
- Don't break the spacing scale for large adjustments — rethink the layout instead.

## Examples

**Video player:** Play icon geometrically centered looked left-heavy; a 2px right shift in the 48px button fixed it.

**Navigation items:** 20px icons beside 14px labels sat low; aligning icon centers to the label's cap-height center and reducing icons to 16px made the row read as one line.

## Common Mistakes

- **Trusting the bounding box.**
- **Large "optical" fixes** hiding real layout problems.
- **One-off nudges** scattered in pages.
- **Mixing icon sets** with different keylines.

## When NOT to Use

- Data grids and tables where strict mathematical alignment aids scanning (numbers right-aligned, tabular figures).
- Spacing systems — use `design-spacing-and-layout-scale`.
