---
name: apply-design-to-code-fidelity
description: Use when turning a design file or mockup (Figma, Sketch, Penpot, a screenshot) into production UI code — by hand or with an AI agent — and the result risks drifting from the design, hardcoding colors and spacing, duplicating components that already exist, or pasting generated code that ignores the project's conventions.
source: Brad Frost, "Atomic Design" (2016); W3C Design Tokens Community Group, Design Tokens Format Module; Nathan Curtis, "Tokens in Design Systems" (EightShapes, 2016); W3C WCAG 2.2; Figma Developer Docs — Dev Mode and MCP server guidance; openai/skills figma-implement-design and figma-create-design-system-rules (Figma Developer Terms)
tags: [design-to-code, design-handoff, design-tokens, visual-fidelity, component-reuse, design-systems, frontend]
related: [write-design-system-token, design-component, design-component-state-matrix, review-ui-before-delivery, design-spacing-and-layout-scale, write-agent-instructions]
---

# Apply Design-to-Code Fidelity

Fetch the exact design node and a reference image, map every value to the project's existing components and tokens, treat generated code as a description of intent rather than final code, implement incrementally, and verify side by side against the reference before calling it done.

## Why This Is Best Practice

**Adopted by:** Design-system teams at companies such as Salesforce (Lightning, where design tokens originated), Shopify (Polaris), GitHub (Primer), and IBM (Carbon) require UI to be built from shared components and tokens rather than raw values; Figma Dev Mode and similar handoff tools exist to expose tokens, variables, and component mappings for exactly this workflow.
**Impact:** Mapping to tokens and existing components keeps new screens consistent with the rest of the product and lets theme or brand changes propagate from one place. Side-by-side validation catches spacing, type, and state mismatches before design review instead of in a round of back-and-forth tickets.
**Why best:** Eyeballing a mockup produces approximate values; pasting design-tool code output introduces hardcoded hex values, one-off components, and a second styling system; building everything new duplicates components the codebase already has.

Sources: Frost, *Atomic Design* (2016); W3C Design Tokens CG; Curtis, "Tokens in Design Systems" (2016); WCAG 2.2; Figma Dev Mode docs

## Steps

### 1. Get the exact source

Work from a link to the specific frame or component (not the whole file) and its variants. Pull structured design data — layout (auto layout/constraints), typography, color variables, spacing, component instances — plus a rendered screenshot of the same node. If the node is too large, fetch the outline first, then each section separately.

### 2. Inventory what the project already has

Before writing code, locate: the component library, token files (CSS variables, theme objects), layout primitives, icon set, and naming conventions. For each element in the design, decide: existing component as-is, existing component with a new variant, or genuinely new component.

### 3. Map design values to tokens

Map each color, font, size, radius, shadow, and spacing value to an existing token. When the design value has no exact token, prefer the nearest token and flag the gap to design rather than hardcoding; adjust minimally only where visual parity demands it, and record why. Never introduce raw hex values or magic pixel numbers into components.

### 4. Translate, don't paste

Design-tool code export (often React + utility classes) describes layout and intent. Rewrite it in the project's framework, styling approach, routing, state, and data-fetching patterns. Use assets supplied by the design (icons, images) rather than substituting a new icon package or placeholders.

### 5. Implement incrementally, validating as you go

Build section by section (layout shell → major regions → components → states). After each, compare against the reference screenshot at the same viewport size. Cover all states the design specifies: hover, focus, active, disabled, loading, empty, error.

### 6. Respect constraints the mockup doesn't show

Implement responsive behavior from the design's constraints or breakpoints; meet WCAG 2.2 AA (contrast, focus visibility, semantics, keyboard). Where accessibility or technical limits require deviating from the design, deviate and document the reason in code and to the designer.

### 7. Verify before signoff

Side-by-side (or overlay) the implementation and the reference: spacing and alignment, typography (family, size, weight, line height), colors, radii and shadows, icon and image rendering, interactive states, and behavior at narrower widths. List any intentional deviations.

### 8. Encode conventions for next time

If this was painful, write the project's design-system rules into the agent instruction file or contributor docs: where components live, which tokens to use, "never hardcode colors", the required fetch → map → implement → verify flow (see `write-agent-instructions`).

## Rules

- Exact node and a reference image before any code.
- Reuse or extend existing components before creating new ones.
- Tokens, never raw values; flag missing tokens instead of inventing them.
- Generated design code is a spec, not the implementation.
- Validate incrementally and at the end, against the same viewport.
- Document every intentional deviation.

## Examples

**Pricing card:** Design uses `#2563EB` and 18px padding. Project has `--color-primary-600: #2563eb` and a 4px spacing scale. Mapped color to the token, padding to `--space-4` (16px) after confirming with the designer that 18px was unintentional. Existing `<Card>` and `<Button variant="primary">` reused; added a `featured` variant to `<Card>` for the highlighted plan. Overlay comparison at 1280px and 375px matched; focus ring added though absent in the mockup, noted to design.

## Common Mistakes

- **Pasting exported code** — brings a second styling system and hardcoded values.
- **Building from the full-page screenshot only** — guessed values, missing states.
- **New component for every element** — duplicates the library.
- **Only checking the default state at one width.**
- **Silent deviations** — designers discover them in production.

## When NOT to Use

- Defining the token system itself — use `write-design-system-token`.
- Designing a component's API from scratch without a mockup — use `design-component`.
- Final polish and accessibility pass after implementation — use `review-ui-before-delivery`.
