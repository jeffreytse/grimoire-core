---
name: design-aligned-card-rows
description: Use when cards sit side by side — pricing plans, feature cards, product tiles, team members, blog teasers — and their titles, prices, feature lists, and buttons start at different heights because content lengths differ, so the row looks messy and comparing across cards is harder.
source: Gestalt principles of continuity and similarity (Wertheimer, 1923); Josef Müller-Brockmann, "Grid Systems in Graphic Design" (1981); W3C CSS Grid Layout Module Level 2 — subgrid (supported in all major browsers since 2023); MDN Web Docs, "Subgrid"; Nielsen Norman Group, "Comparison Tables for Products, Services, and Features"; elayadesign/ai-design-skills figma-designer skill (MIT)
tags: [layout, cards, css-grid, subgrid, pricing-tables, visual-alignment]
related: [design-grid-system, apply-gestalt-principles, design-visual-hierarchy, design-spacing-and-layout-scale, apply-typographic-line-breaking]
---

# Design Aligned Card Rows

Treat a row of cards as one grid: define shared rows for each repeated part (media, title, price, description, list, action), size each row to the tallest card's content, and align every card's parts to those rows so equal elements line up across the row.

## Why This Is Best Practice

**Adopted by:** Swiss grid design (Müller-Brockmann) aligns repeated elements to shared lines; pricing pages of major SaaS products align plan names, prices, and CTAs across columns; CSS Grid Level 2 added `subgrid` specifically so nested items can share a parent grid's tracks, and design tools support equivalent fixed-height regions in auto layout.
**Impact:** Aligned elements are perceived as related (Gestalt similarity and continuity), so users compare price to price and feature to feature across columns with less effort — the core task on pricing and comparison rows. Misaligned buttons and prices make the row look broken and slow comparison.
**Why best:** The alternatives — fixed heights (clip or leave gaps when content changes) or per-card flex stretching only (aligns bottoms but not inner parts) — fail with real content. Shared rows adapt to content while keeping alignment.

Sources: Wertheimer (1923); Müller-Brockmann (1981); CSS Grid Level 2; MDN Subgrid; NN/g comparison tables; elayadesign/ai-design-skills (MIT)

## Steps

### 1. List each card's parts in order

E.g., badge, plan name, price, description, feature list, CTA. Every card uses the same order, even if a part is empty.

### 2. Decide which parts must align

Comparison-critical parts (name, price, CTA, first list item) must align; decorative parts may float.

### 3. Build shared rows

```css
.cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr)); gap: 1.5rem; }
.card  { display: grid; grid-row: span 6; grid-template-rows: subgrid; }  /* one row per part */
```
Each child of `.card` lands in a shared row sized to the tallest card. Without subgrid: equal-height cards (`align-items: stretch`) plus `margin-top: auto` on the CTA as a fallback.

### 4. In design tools

Use the same structure per card with fixed or min heights for the aligned regions, or a table-like frame where rows span all cards; check alignment with real content.

### 5. Handle empty and long content

Keep empty parts as empty rows (so later parts stay aligned); balance long titles (`apply-typographic-line-breaking`); test with the longest real content.

### 6. Re-check responsively

When cards stack on mobile, alignment no longer matters — let each card size to its content.

## Rules

- Same part order in every card.
- Comparison-critical parts align across the row.
- Rows size to content, not fixed heights.
- Empty parts keep their slot.
- Drop cross-card alignment when cards stack.

## Examples

**Pricing row:** Three plans with descriptions of 1, 2, and 3 lines pushed prices and buttons to three heights. With subgrid rows, all prices sit on one line and all "Start free trial" buttons share a baseline; the feature lists start together, so users scan across.

## Common Mistakes

- **Fixed card heights** that clip long content.
- **Aligning only the bottoms** (stretch) while titles and prices drift.
- **Omitting an empty badge row** in one card, shifting everything below.
- **Forcing alignment on stacked mobile cards.**

## When NOT to Use

- Masonry or editorial layouts where varied heights are intentional.
- Dense comparisons with many attributes — use a real comparison table.
- Overall page grid — use `design-grid-system`.
