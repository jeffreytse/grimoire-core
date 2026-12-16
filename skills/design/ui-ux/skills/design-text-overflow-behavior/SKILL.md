---
name: design-text-overflow-behavior
description: Use when UI text must fit components that can't grow freely — names, titles, URLs, IDs, prices, badges, chips, table cells, translated strings, large accessibility font sizes — and text gets cut off without recovery, overflows the layout, breaks words badly, or makes numbers jump.
source: Apple Human Interface Guidelines — Typography and Dynamic Type; Material Design 3 — Typography; W3C WCAG 2.2 SC 1.4.4 Resize Text, 1.4.10 Reflow, 1.4.12 Text Spacing; MDN, CSS overflow-wrap, text-wrap balance, font-variant-numeric; ui-ux-pro-max-skill (nextlevelbuilder), MIT
tags: [text-overflow, truncation, dynamic-type, localization, typography, responsive-design]
related: [apply-responsive-text, apply-typography-hierarchy, design-data-tables, design-spacing-and-layout-scale, apply-hover-content]
---

# Design Text Overflow Behavior

Decide for each text slot whether it wraps, truncates, or scales; prefer wrapping; when truncating, make the full text reachable; let long tokens break safely; use tabular figures for changing numbers; and test with long, translated, and enlarged text.

## Why This Is Best Practice

**Adopted by:** Apple's Dynamic Type and Android's font scaling require layouts to adapt to text up to roughly 2× (and larger accessibility sizes); WCAG requires 200% resize and 320px reflow without loss of content. Localization teams budget for German and Finnish strings 30%+ longer than English. CSS now offers `overflow-wrap: anywhere`, `text-wrap: balance`, and `font-variant-numeric: tabular-nums` for these cases.
**Impact:** Truncated labels hide critical information (which account, which file); WCAG failures from clipped text at large sizes affect low-vision users. Proportional digits make prices and timers shift as values change. Unbroken URLs and IDs cause horizontal overflow on mobile.
**Why best:** The alternatives — fixed-height boxes with clipping, or designing only for short English strings — fail in production data, other languages, and accessibility settings. Explicit per-slot rules prevent these failures.

Sources: Apple HIG Typography; Material 3 Typography; WCAG 2.2 SC 1.4.4, 1.4.10, 1.4.12; MDN CSS references; nextlevelbuilder/ui-ux-pro-max-skill quick reference §5–§6

## Steps

### 1. Inventory text slots

Titles, names, buttons, chips/badges, table cells, nav labels, numbers.

### 2. Choose a behavior per slot

| Slot | Default |
|------|---------|
| Body, descriptions | Wrap |
| Titles, headings | Wrap (balanced for short headings); clamp to 2–3 lines only if needed |
| Names, file names in lists | Truncate middle or end, full text on hover/focus/tap |
| Buttons, nav labels | Wrap or shorten copy; never cut mid-word |
| Chips collections | Wrap the row before shrinking labels; "+n" summary must be operable |

### 3. Make truncated text recoverable

Tooltip on hover and keyboard focus, expand on tap, or full text on the detail view; accessible name contains full text.

### 4. Handle long tokens and numbers

`overflow-wrap: anywhere` on URLs, emails, IDs, user content inside a shrinkable flex/grid child (`min-width: 0`); not `word-break: break-all` on prose. Tabular figures for prices, columns, timers.

### 5. Test with stress content

Longest real names, 30–40% longer translations, RTL, 200% text size, largest Dynamic Type, 320px width.

### 6. Adjust layout, not only text

Let containers grow in height, stack horizontally aligned items at large text sizes, and avoid fixed heights.

## Rules

- Wrap by default; truncate deliberately.
- Every truncation has a way to see the full text.
- No fixed-height text containers without a plan for overflow.
- Long tokens break; prose doesn't break mid-word.
- Numbers that change use tabular figures.
- Test with long, translated, and enlarged text.

## Examples

**File manager list:** Long file names truncated in the middle ("Quarterly-rep…final-v3.pdf") so the extension stays visible; full name in a tooltip and in the accessible name. File size column uses tabular figures; at the largest text size, the row stacks name above metadata.

## Common Mistakes

- **Ellipsis with no recovery.**
- **Fixed-height cards** clipping translated text.
- **`break-all` on paragraphs.**
- **Proportional digits** in timers.
- **Testing only with "Lorem ipsum" and English.**

## When NOT to Use

- Writing shorter copy — use `write-microcopy`.
- Type scale and hierarchy — use `apply-typography-hierarchy`.
- Data-heavy grids — use `design-data-tables` with this for cells.
