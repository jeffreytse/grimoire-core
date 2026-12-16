---
name: design-localization-ready-ui
description: Use when a product's UI will ship in more than one language or in a right-to-left script — or when translated builds show clipped buttons, overlapping labels, wrong plurals, mirrored logos, hard-coded dates and currencies, or layouts that break in Arabic or Hebrew — and the design and components need to work for any locale without per-language redesigns.
source: W3C Internationalization Activity, "Structural markup and right-to-left text in HTML" and "Text size in translation" articles; W3C, "CSS Logical Properties and Values Level 1"; Unicode Consortium, UAX #9 "Unicode Bidirectional Algorithm" and CLDR plural rules; Google Material Design, "Bidirectionality"; Apple Human Interface Guidelines, "Right to left"; owl-listener/designer-skills localization-design (MIT)
tags: [localization, internationalization, rtl, text-expansion, bidirectional-text, design-system]
related: [apply-localization-principles, design-text-overflow-behavior, apply-page-language, design-icon-system, apply-responsive-text]
---

# Design Localization-Ready UI

Design layouts, components, icons, and copy patterns that tolerate text expansion, mirror correctly for right-to-left scripts, and delegate dates, numbers, and plurals to locale data — so translation is a content change, not a redesign.

## Why This Is Best Practice

**Adopted by:** The W3C Internationalization Activity, Material Design's bidirectionality guidance, and Apple's HIG all prescribe flexible containers, logical (start/end) layout, selective icon mirroring, and locale-aware formatting. CSS Logical Properties and platform equivalents (leading/trailing in iOS, start/end in Android) exist so one layout serves both directions. Unicode CLDR supplies the plural, date, and number rules used by ICU and browser `Intl` APIs.
**Impact:** W3C notes that translated text — especially short UI strings — is often much longer than English, so fixed-width buttons and tabs clip or overflow. Retrofitting RTL support or string concatenation after launch requires touching every component.
**Why best:** Designing for the hardest locales from the start is far cheaper than per-locale fixes, and the same flexibility also helps accessibility (larger text, user zoom).

Sources: W3C i18n articles; CSS Logical Properties Level 1; Unicode UAX #9 and CLDR; Material Design "Bidirectionality"; Apple HIG "Right to left"

## Steps

### 1. Size for expansion, not for English

Containers grow with content: min-width rather than fixed width on buttons, tabs, and chips; wrapping allowed for labels; no text baked into images. Pseudo-localize (accented, lengthened strings) in design files and builds to find breaks early.

### 2. Lay out with start and end, not left and right

Use logical properties (`margin-inline-start`, `text-align: start`, leading/trailing constraints) so the layout mirrors automatically when `dir="rtl"`. Navigation, sidebars, progress direction, and swipe/back gestures follow reading direction.

### 3. Mirror icons selectively

Mirror icons that imply direction or time flow (back/forward arrows, chevrons, reply, progress). Do not mirror logos, media play buttons, clocks, checkmarks, or objects that look the same in any culture. Document mirroring per icon in the icon system.

### 4. Handle bidirectional text

Mark the page and isolated user-generated content with direction (`dir`, `<bdi>`, `dir="auto"`) so mixed RTL/LTR strings, numbers, and URLs render in the right order.

### 5. Never assemble sentences from fragments

Use full translatable messages with placeholders and plural/gender support (ICU MessageFormat), because word order and plural categories differ by language (CLDR defines up to six plural forms).

### 6. Delegate formats to locale data

Format dates, times, numbers, currencies, units, names, and addresses through locale APIs (e.g. `Intl`), not hand-built strings. Don't assume name order, postal-code formats, or week start.

### 7. Respect scripts and culture

Provide fonts covering target scripts with real weights; allow taller line height for scripts with tall glyphs. Review colors, imagery, and gestures for cultural meaning with in-market reviewers.

### 8. Verify in real locales

Review screens in a long-text locale (e.g. German), an RTL locale (Arabic or Hebrew), and a CJK locale before release.

## Rules

- No fixed-width text containers.
- Layout uses start/end, never hard-coded left/right.
- Mirror direction, not identity.
- No string concatenation; use ICU messages with plurals.
- Formatting comes from locale data, not code.

## Examples

**Button row:** "Save" fit a 72px fixed button; German "Speichern" and Finnish strings clipped. Switched to padding-based sizing with min-width and allowed the row to stack on narrow screens.

**Hebrew release:** The back arrow mirrored correctly but the video play icon was also flipped and the progress bar filled from the left. Fixed the icon-mirroring rule and moved the progress bar to logical direction.

## Common Mistakes

- **Designing only in English** and discovering overflow after translation.
- **Mirroring everything**, including logos and media controls.
- **Concatenated strings** ("You have " + n + " items").
- **Flags for languages**, which conflate country and language.
- **Hard-coded date formats** like MM/DD/YYYY.

## When NOT to Use

- Adapting marketing content, tone, and cultural references for a market — use `apply-localization-principles`.
- Truncation and wrapping rules for a single component — use `design-text-overflow-behavior`.
- Declaring page language for assistive technology — use `apply-page-language`.
