---
name: review-rendered-slide-deck
description: Use when a slide deck has been generated or heavily edited — by an AI agent, a script, or from a template — and is about to be sent or presented, but nobody has looked at the rendered slides, so overflowing text, overlapping shapes, leftover placeholder text, inconsistent title positions, low-contrast elements, or substituted fonts may reach the audience.
source: Robin Williams, "The Non-Designer's Design Book" (4th ed., 2014) — contrast, repetition, alignment, proximity; Nancy Duarte, "slide:ology" (2008); Garr Reynolds, "Presentation Zen" (2nd ed., 2011); W3C WCAG 2.2 contrast minimums; Microsoft, PowerPoint Accessibility Checker guidance; anthropics/skills pptx (Apache-2.0)
tags: [slide-deck, presentation-qa, visual-qa, design-review, rendering, ai-generated-content, accessibility]
related: [design-presentation-deck, design-pitch-deck, review-ui-before-delivery, design-visual-hierarchy, apply-typography-hierarchy]
---

# Review Rendered Slide Deck

Render every slide to an image, inspect the images with fresh eyes — overflow first, then collisions, spacing, alignment, contrast, and cross-slide consistency — fix what you find, re-render only the changed slides, and stop when the defects are gone.

## Why This Is Best Practice

**Adopted by:** Presentation designers (Duarte, Reynolds) and publication workflows proof the output, not the source; Williams' contrast-repetition-alignment-proximity principles are the standard checklist for layout. Anthropic's pptx skill makes rendered visual QA mandatory because first renders of generated decks usually contain a few real defects.
**Impact:** Text cut off at a box edge, a footer colliding with a chart, or a title jumping position between slides is immediately visible to an audience and undermines the content. These defects are invisible in the generating code or XML, and authors who just wrote that code see what they intended, not what rendered.
**Why best:** Validating the file structure proves the deck opens, not that it looks right. A content-only read misses layout. Inspecting rendered images — ideally by a reviewer who didn't build the deck — catches what the audience will see.

Sources: Williams (2014); Duarte (2008); Reynolds (2011); WCAG 2.2; Microsoft Accessibility Checker; anthropics/skills pptx

## Steps

### 1. Check content first

Extract all slide text. Look for missing content, typos, wrong order, and leftover placeholders (`lorem`, `ipsum`, `TODO`, `[insert`, `xxxx`, "click to add title").

### 2. Render to images

Convert the deck to PDF and then per-slide images. Note fonts the renderer substituted: if the deck uses a font the renderer lacks, text widths in the preview are approximate — leave ~10% slack in those boxes rather than trusting the preview.

### 3. Inspect each slide with fresh eyes

Use a second person or a fresh agent if available. Check, in this order:
1. **Overflow** — text cut off or spilling past a box or slide edge (most common, always visible).
2. **Collisions** — text through shapes, footers or source lines touching content, stacked elements.
3. **Spacing** — elements nearly touching (< ~0.3"), uneven gaps, margins under ~0.5".
4. **Alignment** — columns and similar elements not aligned.
5. **Contrast** — light text on light backgrounds, dark icons on dark fills; meet WCAG contrast.
6. **Breaks** — a word split mid-word or a number separated from its unit across lines.
7. **Template remnants** — decorations positioned for the old text (an underline sized for a one-line title that now wraps).

### 4. Compare slides with each other

Same-type slides keep titles at the same position, font, size, and alignment; chart axis and data labels look identical across charts; spacing rhythm is consistent. Look at thumbnails side by side.

### 5. Fix at the source and re-render changed slides

When text doesn't fit, cut words, enlarge the container, or split the slide — don't shrink below readable floors (roughly 14pt body, 10pt captions for a projected deck). Re-render only the slides you changed and re-inspect them.

### 6. Stop when clean

Expect a few real issues on first render; fix them and stop rather than endlessly polishing.

## Rules

- Review the rendered output, never just the code or text.
- Overflow is checked first, on every slide.
- Compare same-type slides against each other.
- Fix by editing content or layout, not by shrinking type below the floor.
- Preview fonts you can't render faithfully with slack, not trust.

## Examples

**Generated quarterly review:** Text extraction finds "[insert Q3 metric]" on slide 7. Renders show slide 4's bullets spilling below the footer and slide 9's title 40px lower than other content slides. Fixes: fill the metric, split slide 4 into two, align slide 9's title to the master. Re-render slides 4, 4b, 7, 9 only — clean.

**Template reuse:** A title underline in the template was placed for one-line titles; replaced titles wrap to two lines and the underline strikes through them. Remove the underline and use whitespace.

## Common Mistakes

- **Declaring done after the file validates.**
- **Reviewing your own render immediately after writing the code** — you see what you expected.
- **Fixing overflow by shrinking font** until it's unreadable.
- **Checking slides in isolation**, missing drifting titles and inconsistent charts.
- **Re-rendering everything after every fix** instead of the changed slides.

## When NOT to Use

- Planning the story, structure, or design of a deck — use `design-presentation-deck` or `design-pitch-deck`.
- Reviewing web or app UI — use `review-ui-before-delivery`.
- Decks you present from a live design tool where you already see exactly what the audience sees.
