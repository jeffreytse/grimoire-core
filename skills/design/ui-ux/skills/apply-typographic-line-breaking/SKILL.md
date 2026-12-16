---
name: apply-typographic-line-breaking
description: Use when headlines, hero text, card titles, or short paragraphs break badly on the web — a single word stranded on the last line, a phrase like "of the" split across lines, a ragged right edge with one very long and one very short line, or breaks that change meaning — and the fix so far has been fiddling with container widths per screen.
source: Robert Bringhurst, "The Elements of Typographic Style" (4th ed., 2012) — rag, widows and orphans, measure; W3C CSS Text Module Level 4 — text-wrap balance and pretty; MDN Web Docs, "text-wrap"; Chrome for Developers, "CSS text-wrap balance" (2023) and "text-wrap pretty" (2023); W3C WCAG 2.2 SC 1.4.10 Reflow; elayadesign/ai-design-skills landing-page-design skill (MIT)
tags: [typography, line-breaks, headlines, orphans, text-wrap, responsive-text]
related: [apply-typography-hierarchy, design-text-overflow-behavior, apply-responsive-text, design-landing-page-copy, design-visual-hierarchy]
---

# Apply Typographic Line Breaking

Cap headline width, let the browser balance short headings and avoid single-word last lines in body text, break hero headlines by hand only at phrase boundaries, and keep every break responsive so it never causes overflow on small screens.

## Why This Is Best Practice

**Adopted by:** Book and editorial typography has long treated a good rag and the avoidance of stranded words as basic craft (Bringhurst); newspapers and magazines hand-set headline breaks. CSS Text Level 4 standardized `text-wrap: balance` for headings and `text-wrap: pretty` for paragraphs, shipped in Chromium (2023) and other engines, so the craft is now cheap on the web.
**Impact:** A headline that splits a phrase ("Ship faster with / less / meetings") reads slower and can change meaning; a one-word last line makes a block look unfinished and wastes vertical space. Balanced, phrase-aware breaks make headlines scan as units of meaning.
**Why best:** The alternatives — accepting the browser's greedy wrap, or narrowing containers per breakpoint — produce stranded words or fragile layouts. Measure limits plus `balance`/`pretty`, with manual breaks reserved for the hero, fix most cases with almost no maintenance.

Sources: Bringhurst (2012); CSS Text 4; MDN `text-wrap`; Chrome for Developers (2023); WCAG 2.2; elayadesign/ai-design-skills (MIT)

## Steps

### 1. Set the measure

Cap headline and subheadline width (e.g., ~680px or ~20–30 characters for large heroes) and body text at ~45–75 characters per line (`max-width: 65ch`).

### 2. Apply wrapping rules by text type

```css
h1, h2, h3, .card-title { text-wrap: balance; }   /* short multi-line text */
p, li, figcaption       { text-wrap: pretty; }    /* avoid one-word last lines */
```
`balance` is for short blocks (engines limit it to a few lines); unsupported browsers fall back to normal wrapping.

### 3. Break the hero by meaning

Read the headline aloud and break where the thought breaks — between clauses or ideas, never inside a noun phrase, after an article or preposition, or between a number and its unit. Use `<br>` (or separate spans) only at those points; prefer a two-line structure that also works as one line.

### 4. Make manual breaks responsive

Hide manual breaks on narrow screens (`br.desktop-only { display: none }` below the breakpoint) or use spans with `display: block` only at larger sizes, so mobile falls back to balanced wrapping.

### 5. Keep units together

Non-breaking spaces between numbers and units, initials, and short brand names (`10&nbsp;minutes`, `Q3&nbsp;2025`).

### 6. Check across widths and languages

Test at 320, 390, 768, and 1440px and with the longest translation; fix by rewriting copy before forcing breaks.

## Rules

- Cap measure for headlines and body text.
- `balance` on headings; `pretty` on paragraphs.
- Manual breaks only at phrase boundaries, and responsive.
- Never split a number from its unit or an article from its noun.
- Rewrite the copy when breaks can't be fixed with layout.

## Examples

**Hero headline:** "Turn support tickets into a weekly bug report" wrapped at 1440px as "Turn support tickets into a weekly bug / report." A manual break after "tickets" gives "Turn support tickets / into a weekly bug report"; on mobile the break is hidden and `balance` produces two even lines.

**Feature cards:** Titles in a three-card row each ended with a single word; `text-wrap: balance` on `.card-title` evened them without changing card widths.

## Common Mistakes

- **Narrowing containers** to force breaks, which breaks other widths.
- **Hard `<br>` on mobile**, causing one-word lines or overflow.
- **`balance` on long paragraphs** (ignored or slow); use `pretty`.
- **Breaking inside phrases** for visual symmetry.
- **Forgetting translations.**

## When NOT to Use

- Overflow, truncation, and clamping — use `design-text-overflow-behavior`.
- Choosing sizes and hierarchy — use `apply-typography-hierarchy`.
- Print or book typesetting with hyphenation and justification engines.
