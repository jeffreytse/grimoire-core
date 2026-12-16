---
name: write-design-spec
description: Use when a design is ready for engineering to build and the handoff is just a link to the mockups — so developers guess spacing, states, truncation, motion, keyboard behavior, and edge cases, and the shipped result drifts from the design or ships only the happy path.
source: Dan Brown, "Communicating Design" (2nd ed., 2010) — design documentation and annotation; Figma Help Center — Dev Mode, annotations and measurements; W3C WCAG 2.2 and WAI-ARIA Authoring Practices Guide; W3C Design Tokens Community Group format; owl-listener/designer-skills handoff-spec (MIT)
tags: [design-handoff, design-specification, annotations, design-tokens, developer-collaboration, edge-cases]
related: [design-component-state-matrix, write-design-system-token, apply-design-to-code-fidelity, design-text-overflow-behavior, design-empty-states, run-design-qa, write-annotated-wireframe]
---

# Write Design Spec

Hand off a design as a spec that a developer can build without guessing: token-referenced visuals, every state, interaction and motion values, content rules and limits, assets, accessibility behavior, and edge cases — then walk through it together and keep it updated.

## Why This Is Best Practice

**Adopted by:** Design teams pair mockups with annotations and specs (Dan Brown's design-documentation practice); Figma Dev Mode, Zeplin, and similar tools exist because handoff needs measurements, tokens, and notes, not just pictures. Design systems reference tokens so specs survive theme changes; WAI-ARIA practices define the keyboard and screen-reader behavior specs must state.
**Impact:** Most design–implementation drift comes from unspecified behavior — states, truncation, responsive rules, focus order — not from misreading a color. Writing them down before build turns late QA rework into early questions; walking through the spec surfaces feasibility issues while they're cheap.
**Why best:** The alternatives — "it's in Figma", or a long document nobody reads — leave behavior to interpretation or bury it. A structured, token-based spec attached to the design, reviewed live, is fast to consume and checkable in QA.

Sources: Brown (2010); Figma Dev Mode docs; WCAG 2.2 and WAI-ARIA APG; W3C DTCG; owl-listener/designer-skills (MIT)

## Steps

### 1. Scope and link

What's being built, user story or ticket, the frames covered, what's out of scope, open questions.

### 2. Visual spec by token

Spacing, color, type style, radius, elevation, and breakpoints as token names (`space/300`, `Text/Primary`, `Heading 3`), not raw values; redlines only where layout is complex.

### 3. States and interactions

Every state per component (`design-component-state-matrix`); triggers and results for click, hover, keyboard, gestures; motion duration, easing, and properties; reduced-motion behavior.

### 4. Content rules

Character limits, wrap vs truncate vs clamp (`design-text-overflow-behavior`), dynamic data min/max, localization expansion and RTL, empty, loading, and error copy (`design-empty-states`).

### 5. Accessibility

Heading structure, landmarks, tab order, focus management for dialogs and route changes, accessible names, ARIA roles where native elements don't suffice, contrast notes.

### 6. Assets and data

Icons (SVG, naming), image sizes and formats, fonts; components to reuse; data and API assumptions.

### 7. Edge cases

Longest and shortest content, zero and many items, slow network, permission denied, offline, each breakpoint.

### 8. Walk through and maintain

Review with the developer before build; log decisions and changes in the spec; use it as the QA checklist (`run-design-qa`).

## Rules

- Reference tokens and styles, not raw values.
- Specify behavior and states, not just appearance.
- Include content limits and edge cases.
- State keyboard and screen-reader behavior.
- Walk through it live; keep it current.

## Examples

**Comment thread feature:** Spec lists tokens for spacing and colors, 7 states for the comment composer (including submitting and failed), 3-line clamp with "Show more" for long comments, mention autocomplete keyboard behavior, focus returning to the composer after posting, empty-thread copy, and behavior at 320px. Walkthrough surfaced that mentions need an API endpoint; scope adjusted before sprint start.

## Common Mistakes

- **Mockups only, happy path only.**
- **Hex values instead of tokens.**
- **No truncation or localization rules.**
- **No keyboard or focus spec.**
- **Spec written after build** or never updated.

## When NOT to Use

- Reusable library components — document them in the design system.
- Early concept exploration — use `write-annotated-wireframe` or prototypes.
- Verifying the built result — use `run-design-qa`.
