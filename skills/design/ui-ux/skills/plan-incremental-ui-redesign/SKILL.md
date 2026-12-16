---
name: plan-incremental-ui-redesign
description: Use when an existing website or app looks dated, generic, cheap, or "AI-made" and someone — a designer, developer, or AI coding agent — is asked to improve, polish, or redesign it, and the temptation is to rewrite it from scratch or change everything at once, risking broken features, a stalled project, and users who no longer recognize the product.
source: Jakob Nielsen, "Iterative User-Interface Design" (IEEE Computer, 1993); Martin Fowler, "StranglerFigApplication" (2004); Michael Feathers, "Working Effectively with Legacy Code" (2004); Nielsen Norman Group, "10 Usability Heuristics" and heuristic evaluation; elayadesign/redesign-skill redesign-existing-projects (MIT), adapted from Leonxlnx/taste-skill (MIT)
tags: [redesign, ui-audit, incremental-change, design-debt, visual-polish, legacy-ui]
related: [run-heuristic-evaluation, review-ui-before-delivery, prevent-generic-ai-ui-aesthetic, write-design-system-token, design-component-state-matrix, apply-realistic-prototype-content, review-website-launch-readiness]
---

# Plan Incremental UI Redesign

Scan the existing product and its stack, audit it against a fixed design system and checklist, report the diagnosis for approval before touching anything, then apply small, tested fixes in order of visual impact versus risk — inside the existing stack, never a rewrite.

## Why This Is Best Practice

**Adopted by:** Iterative design (Nielsen, 1993) and incremental replacement of legacy systems (Fowler's strangler fig, Feathers's characterization tests) are standard in product and engineering teams; large consumer products roll out visual changes gradually and behind flags. Heuristic evaluation is the established way to diagnose an interface before changing it.
**Impact:** Nielsen's iterative-design case studies showed usability improving substantially with each iteration. Rewrites, by contrast, stall, regress working features, and disorient users. Ordered, reviewable changes deliver visible improvement early (type and color changes are high impact, low risk) and keep every step reversible.
**Why best:** The alternatives — a from-scratch rebuild, or unordered tweaks — either take too long and break things, or produce churn without a coherent result. Diagnose → approve → prioritized small fixes gives the biggest improvement per unit of risk.

Sources: Nielsen (1993); Fowler (2004); Feathers (2004); NN/g heuristic evaluation; elayadesign/redesign-skill (MIT)

## Steps

### 1. Scan the stack and current patterns

Framework, styling method (Tailwind version, CSS modules, styled-components, vanilla), component library, existing tokens, dependencies. Note what's used, not what you'd prefer.

### 2. Fix the target design values first

Fonts, palette, spacing and radius scales, icon set, motion curves — from the brand or design system (`write-design-system-token`). If a value isn't defined, ask; don't invent one mid-fix.

### 3. Audit and write the diagnosis

Walk a checklist by area and list concrete findings with locations:

| Area | Look for |
|------|----------|
| Typography | Default or mixed fonts, off-scale sizes, weak hierarchy, wide measure |
| Color and surfaces | Off-palette colors, multiple accents, gradient washes, inconsistent shadows |
| Layout | No max width, ad hoc spacing, misaligned card rows, generic three-card rows |
| States | Missing hover, focus, pressed, loading, empty, error; dead links |
| Content | Placeholder copy, hype words, weak CTAs, invented facts |
| Code | Div soup, inline styles, magic z-index, missing alt and meta |
| Omissions | Legal links, 404, skip link, form validation |

### 4. Report and let the owner veto

Share the diagnosis and planned order before changes; drop or defer vetoed items.

### 5. Fix in impact/risk order

1. Typography (font, weights) 2. Color and surface cleanup 3. Interaction states 4. Layout and spacing 5. Motion 6. Generic component patterns 7. Loading, empty, error states 8. Copy 9. Type-scale polish.

### 6. Keep each change small and verified

One area per change set; run tests and click through key flows after each; screenshot before and after; commit separately so any step can be reverted. Check the dependency file before adding any library.

## Rules

- No rewrites or framework migrations as part of a redesign.
- Diagnose and get approval before fixing.
- Every new value comes from the defined design values.
- Small, separately reviewable, tested changes.
- Don't break existing functionality.

## Examples

**AI-built SaaS site:** Audit found two fonts, 11 grays, a purple-blue gradient hero, no focus rings, "Learn more" CTAs, and no 404. Owner vetoed changing the logo color. Six change sets over two days: font consolidation, palette snap, states, spacing scale, copy pass, launch omissions — each tested and screenshotted. No features broke; the site looked deliberate after the first two changes.

## Common Mistakes

- **Starting with a rewrite** in a new framework.
- **Fixing before reporting**, surprising the owner.
- **Inventing values** instead of using the system.
- **Giant diffs** mixing layout, copy, and code changes.
- **Skipping regression checks** after visual changes.

## When NOT to Use

- Greenfield builds — use `design-landing-page-structure` or the relevant design skill.
- Fundamental product or IA problems — research first (`run-heuristic-evaluation`, user research).
- A final pre-ship pass — use `review-ui-before-delivery`.
