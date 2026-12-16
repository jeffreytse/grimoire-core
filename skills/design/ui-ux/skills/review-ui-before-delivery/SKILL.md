---
name: review-ui-before-delivery
description: Use when a UI screen, component, or app — built by a person or an AI coding agent — is about to be handed off, merged, or shipped, and nobody has run a final pass on small screens, dark mode, large text, reduced motion, touch targets, states, and accessibility, so obvious polish and accessibility defects reach users.
source: W3C WCAG 2.2 and WAI "Easy Checks — A First Review of Web Accessibility"; Apple Human Interface Guidelines; Material Design 3; Atul Gawande, "The Checklist Manifesto" (2009); ui-ux-pro-max-skill pre-delivery checklist (nextlevelbuilder), MIT
tags: [ui-review, pre-delivery-checklist, quality-assurance, accessibility, dark-mode, responsive-design]
related: [design-operational-checklist, audit-usability, design-accessibility-standards, design-component-state-matrix, run-heuristic-evaluation]
---

# Review UI Before Delivery

Before delivering UI, run a short, fixed checklist on real conditions — smallest phone width and landscape, dark mode, largest text, reduced motion, keyboard and screen reader, touch targets, safe areas, and all component states — and fix critical items before shipping.

## Why This Is Best Practice

**Adopted by:** W3C's "Easy Checks" offers a quick first accessibility review; design-system teams and agencies run pre-release UI QA checklists; checklists are proven in aviation and surgery for catching omissions (Gawande). AI coding-agent skill collections such as ui-ux-pro-max include a canonical pre-delivery checklist because agent-generated UI often misses these edge conditions.
**Impact:** WebAIM's annual Million report has repeatedly found detectable WCAG failures on over 95% of top home pages — most commonly low contrast, missing alt text, and missing labels, all catchable in a quick review. Dark-mode contrast, large-text layouts, and safe-area bugs are frequently missed because designers test only default settings.
**Why best:** The alternatives — relying on design review of mockups, or waiting for user bug reports — miss conditions that only appear on devices and settings. A short final pass on those conditions catches the most common defects cheaply.

Sources: W3C WAI, "Easy Checks"; WebAIM Million report (annual); Gawande (2009); Apple HIG; Material 3; nextlevelbuilder/ui-ux-pro-max-skill pro-rules (Pre-Delivery Checklist)

## Steps

### 1. Set up test conditions

Smallest supported width (e.g., 375px) and landscape; desktop width; light and dark; largest text size/200% zoom; reduced motion on; keyboard only; a screen reader (VoiceOver/TalkBack/NVDA).

### 2. Check critical items (must fix)

- [ ] Text contrast ≥4.5:1 (3:1 large text and UI parts) in light and dark
- [ ] All interactive elements keyboard-reachable, visible focus, logical order
- [ ] Icon-only controls and images have accessible names/alt text
- [ ] Touch targets ≥44pt / 48dp; nothing under notch or home indicator
- [ ] No horizontal scroll; zoom not disabled; content reflows at large text

### 3. Check interaction quality

- [ ] Pressed/hover/focus/disabled/loading/error states present and layout-stable
- [ ] Loading feedback for async actions; double submit prevented
- [ ] Errors are specific and placed next to fields
- [ ] Destructive actions confirmed or undoable
- [ ] Animations respect reduced motion and don't block input

### 4. Check visual consistency

- [ ] One icon family, no emoji icons
- [ ] Spacing, radius, elevation from tokens; no hardcoded colors
- [ ] One primary action per screen
- [ ] Empty, loading, and error states designed

### 5. Record and fix

Log failures with screenshots; fix critical items before delivery; schedule the rest.

### 6. Improve the checklist

Add items when a defect escapes to users; remove items that never fail.

## Rules

- Test real conditions, not just default settings.
- Critical accessibility and layout items block delivery.
- Check light and dark independently.
- Keep the checklist short enough to run every time.
- Update it after escaped defects.

## Examples

**AI-generated settings screen:** Review finds icon buttons without labels, emoji used for section icons, a save bar hidden behind the home indicator, and gray-on-dark text at 3.1:1. All four fixed in 30 minutes before merge.

## Common Mistakes

- **Testing only on a large monitor.**
- **Assuming dark mode inherits contrast.**
- **Skipping keyboard and screen reader.**
- **Checklist bloat** so nobody runs it.
- **Shipping known critical failures** "to fix later."

## When NOT to Use

- Full accessibility conformance audits — use `design-accessibility-standards`.
- Usability evaluation with users — use `run-usability-test`.
- Early concept reviews — use `run-heuristic-evaluation`.
