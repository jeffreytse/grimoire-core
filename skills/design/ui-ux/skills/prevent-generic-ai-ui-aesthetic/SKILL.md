---
name: prevent-generic-ai-ui-aesthetic
description: Use when an AI agent (or a rushed designer) is building a new page, landing site, or UI from a brief that leaves the visual direction open, and the result keeps converging on the same templated look — cream background with a serif and terracotta accent, identical rounded cards with soft grey shadows, ALL-CAPS eyebrow labels, gradient washes, 01/02/03 markers, fade-up on every section — so the design reads as generated rather than made for this subject.
source: Robert Bringhurst, "The Elements of Typographic Style" (4th ed., 2012); Matthew Butterick, "Practical Typography" (online, line length and type choice); W3C WCAG 2.2 (contrast, focus visible, reduced motion); Nielsen Norman Group, "Aesthetic-Usability Effect" (2017); anthropics/skills frontend-design (Apache-2.0)
tags: [visual-design, ai-generated-design, design-tokens, typography, distinctive-design, frontend-aesthetics, design-critique]
related: [design-visual-style-direction, apply-typography-hierarchy, design-visual-hierarchy, write-design-system-token, apply-motion-design, review-ui-before-delivery, write-microcopy, apply-ai-writing-tell-removal]
---

# Prevent Generic AI UI Aesthetic

Ground every visual choice in the brief's subject, write a small token plan before code, test that plan against the known defaults that generated interfaces collapse into, and revise anything that would fit any other project equally well.

## Why This Is Best Practice

**Adopted by:** Design studios and in-house brand teams treat a written direction (palette, type, layout concept, principles) reviewed against the brief as the gate before production; Bringhurst's typographic method and WCAG 2.2 set the quality floor. Anthropic's own frontend-design skill codifies the same plan → review-against-defaults → build → critique loop for AI agents because model output clusters around a handful of recognizable looks.
**Impact:** Visual quality shapes perceived usability and trust (NN/g aesthetic-usability effect). When every generated page shares one kit, users and clients recognize it as template work and discount the product; the structural devices it scatters (numbered markers, eyebrows, dividers) also mislead, because they stop encoding real information.
**Why best:** The alternatives — picking a style from a mood list, or iterating on screenshots until it "looks nice" — either import someone else's defaults or never question them. Writing the plan first makes the defaults visible and cheap to change before any CSS exists.

Sources: Bringhurst (2012); Butterick, *Practical Typography*; W3C WCAG 2.2; NN/g (2017); anthropics/skills frontend-design

## Steps

### 1. Name the subject, audience, and job

If the brief doesn't say what the product is, propose one concrete subject, the audience, and the page's primary job, and confirm it. Distinctive choices come from the subject's world — its materials, vernacular, artifacts, and industry conventions. A toy for 8–11-year-olds and a dashboard for bond analysts must not share a palette.

### 2. Write a compact token plan

- **Color** — 4–6 named hex values with roles (base, surface, ink, accent…).
- **Type** — one or two families with roles; if two, make them clearly distinct. Set a real type scale.
- **Layout** — a one-sentence concept plus an ASCII wireframe; state alignment (left, centered, justified).
- **Principles** — two or three sentences on what makes this page specific to the subject.

### 3. Review the plan against the default clusters

Check each axis the brief left open against the looks generated UIs converge on:

| Default cluster | Tells |
|---|---|
| Warm editorial | Cream background (~#F4F1EA), high-contrast serif display, terracotta/clay accent |
| Dark neon | Near-black background with one acid-green or vermilion accent |
| Faux broadsheet | Hairline rules, zero radius, dense newspaper columns |
| SaaS card kit | Everything in identical rounded cards, one radius everywhere, the same soft grey shadow, gradient washes |
| Template chrome | Tracked ALL-CAPS eyebrow above every heading, "A · B · C" meta strings, "WORD — fragment" labels, #111 instead of black, monospace data labels, "→" on every link |

Ask: "Would a similar prompt for a different subject have produced this?" If yes, revise that axis and write down what changed and why. Any of these looks is legitimate when the brief asks for it — the brief's words always win.

### 4. Make structure carry information

Borders, numbering, eyebrows, dividers, and labels must encode something. Use 01/02/03 only for real sequences (steps, timelines). Drop labels that restate the heading below them.

### 5. Spend boldness in one place

Choose one memorable element — the hero type treatment, an interactive demo, an image — and keep everything around it quiet. Use one orchestrated motion moment rather than fade-and-slide on every section; motion that responds to user action is fine.

### 6. Build to a silent quality floor

Responsive to mobile, visible keyboard focus, `prefers-reduced-motion` respected, WCAG contrast met, body line length under ~80 characters. Watch CSS specificity so section-level and component-level spacing rules don't cancel each other.

### 7. Critique the rendered result

Screenshot and look at it fresh. Remove one accessory. Check copy too — generic headlines and "Submit" buttons make a page feel templated as much as visuals do.

## Rules

- Confirm the subject before designing; build with its real content, not lorem ipsum.
- Plan tokens in writing before code; review the plan before building.
- Follow the brief exactly where it specifies; spend freedom only where it doesn't.
- Every structural device encodes information.
- One bold element; the rest disciplined.
- Accessibility and responsiveness are non-negotiable, not features to announce.

## Examples

**Specialty coffee roaster landing page:** First plan — cream background, serif display, terracotta accent, three rounded feature cards with 01/02/03. Review flags warm-editorial cluster and fake numbering (features aren't a sequence). Revised — palette drawn from roast-level color cards (green bean, cinnamon, full-city, near-black espresso), a condensed grotesque echoing sack stenciling, hero built around a live roast curve chart; features become a roast-profile table.

**Internal ops dashboard:** Brief says "match our existing dark theme." Dark neon is a default cluster, but the brief pinned it — follow it, and spend effort on information density and legible numerals instead.

## Common Mistakes

- **Skipping the plan** and iterating on code until it looks fine — the defaults never get questioned.
- **Swapping one default for another** (cream → near-black + acid green) instead of deriving from the subject.
- **Decorative numbering and eyebrows** that encode nothing.
- **Accenting one word** in a headline with italic or color as the only typographic idea.
- **Motion everywhere** — hover lifts on every card, staggered entrances on every section.
- **Ignoring the brief** to be "distinctive" when it specified the look.

## When NOT to Use

- An established design system or brand guide already dictates the visual language — apply it (`write-design-system-token`, brand guidelines).
- Choosing among named style families for a product line — use `design-visual-style-direction`.
- Pure accessibility or polish pass on an existing UI — use `review-ui-before-delivery`.
