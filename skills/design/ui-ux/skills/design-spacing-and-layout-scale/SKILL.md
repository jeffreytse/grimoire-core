---
name: design-spacing-and-layout-scale
description: Use when a UI's spacing, widths, breakpoints, and layering are chosen ad hoc — random padding values, inconsistent max-widths, z-index wars, content hidden behind fixed bars or the notch, 100vh bugs on mobile — and you need systematic scales for spacing, breakpoints, containers, density, and stacking.
source: Material Design 3 — Layout (spacing, window size classes) and 8dp grid; Apple Human Interface Guidelines — Layout and safe areas; Josef Müller-Brockmann, "Grid Systems in Graphic Design" (1981); Robert Bringhurst, "The Elements of Typographic Style" (1992) — measure; web.dev, viewport units and CSS env() safe-area insets; ui-ux-pro-max-skill (nextlevelbuilder), MIT
tags: [spacing-scale, layout, breakpoints, z-index, safe-area, responsive-design]
related: [design-grid-system, apply-mobile-first-design, write-design-system-token, design-visual-hierarchy, design-touch-interactions]
---

# Design Spacing and Layout Scale

Define a small set of scales — spacing (4/8-based), breakpoints, container widths, readable line length, z-index layers, and density levels — encode them as tokens, and lay out every screen only with those values, reserving space for safe areas and fixed elements.

## Why This Is Best Practice

**Adopted by:** Material Design's 8dp grid and 4dp baseline, Apple's safe-area layout guides, and utility frameworks like Tailwind's spacing and breakpoint scales are industry standards. Design systems (Carbon, Polaris, Atlassian) publish spacing and layering tokens. Typographers recommend 45–75 characters per line (Bringhurst).
**Impact:** Consistent spacing creates visual rhythm and grouping (Gestalt proximity), making hierarchy readable. Ad hoc values multiply CSS, cause misalignment across screens, and z-index escalation bugs (modals under headers). Mobile `100vh` and missing safe-area insets cause hidden buttons on modern phones.
**Why best:** The alternatives — eyeballing each screen, or pixel-perfect one-offs — don't scale across teams and devices. Scales make layout decisions fast, consistent, and responsive.

Sources: Material Design 3 Layout; Apple HIG Layout; Müller-Brockmann (1981); Bringhurst (1992); web.dev on `dvh` and `env(safe-area-inset-*)`; nextlevelbuilder/ui-ux-pro-max-skill quick reference §5 and pro-rules (Layout & Spacing)

## Steps

### 1. Set the spacing scale

4-based: 4, 8, 12, 16, 24, 32, 48, 64, 96. Define section-spacing tiers by hierarchy (e.g., 16 within groups, 24 between groups, 48 between sections).

### 2. Set breakpoints and gutters

Mobile-first (`apply-mobile-first-design`), e.g., 375 / 768 / 1024 / 1440, with gutters growing on wider screens and in landscape.

### 3. Set containers and measure

Consistent max-width for content (e.g., 1200–1280px); body text 45–75 characters per line (35–60 on mobile); no edge-to-edge paragraphs on tablets.

### 4. Define density levels

Comfortable for marketing/consumer screens, compact for dashboards and admin tools — as token sets, not one-off tweaks. Keep touch targets intact at any density.

### 5. Define the stacking scale

Named z-index layers: base 0, raised 10, sticky 20, dropdown 40, overlay 100, modal 1000, toast 1100. No raw numbers in components.

### 6. Reserve space for the device and fixed UI

Apply safe-area insets to fixed headers, tab bars, and CTA bars; add content insets so lists aren't hidden behind fixed bars; use `dvh`/`svh` instead of `100vh` on mobile; never cause horizontal scroll; never disable zoom.

## Rules

- Only scale values in layouts.
- Mobile-first breakpoints, consistent across the product.
- Readable line length at every size.
- Named z-index layers only.
- Safe areas and fixed bars always reserved.
- No horizontal scroll; zoom stays enabled.

## Examples

**Checkout page fix:** The "Pay" bar was hidden behind the iPhone home indicator and the cookie banner overlapped the modal. Applied `padding-bottom: env(safe-area-inset-bottom)`, replaced `100vh` with `100dvh`, moved z-indexes to named tokens (modal above banner), and replaced 17 distinct padding values with 6 scale steps.

## Common Mistakes

- **Arbitrary spacing** (13px, 22px).
- **z-index: 9999** escalation.
- **Full-width text** on wide screens.
- **Content under fixed bars.**
- **Disabling zoom** with viewport meta.

## When NOT to Use

- Editorial grid design for print — use `design-grid-system`.
- Defining token naming — use `write-design-system-token`.
- Choosing visual style — use `design-visual-style-direction`.
