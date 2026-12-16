---
name: design-z-index-scale
description: Use when a web front end has stacking bugs — dropdowns hidden behind sticky headers, modals under toasts, tooltips clipped inside cards — and the codebase is full of arbitrary z-index values like 999, 9999, and 2147483647 that developers keep raising to win, without understanding stacking contexts.
source: W3C CSS 2.1 Appendix E (Elaborate description of stacking contexts) and CSS Positioned Layout Module Level 3; MDN Web Docs, "Stacking context" and "isolation"; Josh W. Comeau, "What the heck, z-index??" (2021); WHATWG HTML — dialog element and the top layer; elayadesign/redesign-skill (MIT)
tags: [css, z-index, stacking-context, frontend-architecture, design-tokens, layering]
related: [design-elevation-and-shadow-system, write-design-system-token, apply-hover-content, audit-web-interface-code, design-spacing-and-layout-scale]
---

# Design Z-Index Scale

Replace magic z-index numbers with a small named layer scale, create stacking contexts deliberately (and isolate components so internal z-indexes stay local), and use the browser's top layer for dialogs and popovers instead of escalating numbers.

## Why This Is Best Practice

**Adopted by:** Design systems and CSS frameworks ship z-index tokens (Bootstrap's `$zindex-dropdown`, `$zindex-modal`; Tailwind's `z-*` scale; MUI's `theme.zIndex`). The CSS specs define stacking contexts precisely, and modern HTML provides the top layer (`<dialog>`, Popover API) so overlays escape them.
**Impact:** z-index only orders elements within the same stacking context; any ancestor with `transform`, `opacity < 1`, `filter`, `position` + z-index, or `isolation: isolate` creates a new context. Raising numbers can't fix an element trapped in a lower context, which is why "9999 wars" escalate and still fail.
**Why best:** The alternatives — bigger numbers, or `!important` — mask the cause. Named layers plus deliberate contexts make stacking predictable and reviewable.

Sources: CSS 2.1 Appendix E; CSS Positioned Layout 3; MDN stacking context; Comeau (2021); WHATWG HTML top layer; elayadesign/redesign-skill (MIT)

## Steps

### 1. Inventory current values

Search for `z-index` and `z-[` and list each value with its component and purpose.

### 2. Define the global layer scale

```css
:root {
  --z-base: 0;     --z-raised: 10;   --z-sticky: 100;
  --z-dropdown: 200; --z-overlay: 300; --z-modal: 400; --z-toast: 500;
}
```
Few levels, gaps between them, names by role, ordered to match elevation (`design-elevation-and-shadow-system`).

### 3. Isolate component internals

Give components that use z-index internally `isolation: isolate` so small local values (1, 2) never compete globally.

### 4. Use the top layer for overlays

`<dialog>` with `showModal()` and the Popover API render above everything without z-index; otherwise portal overlays to the end of `body`.

### 5. Debug by stacking context, not numbers

When something is hidden, find the ancestor creating a context (transform, opacity, filter, will-change, position + z-index) using DevTools layers or stacking-context inspection; fix structure there.

### 6. Enforce

Lint (e.g., Stylelint rule or custom check) to forbid raw z-index numbers outside the token file.

## Rules

- Only named layer tokens globally.
- Local z-index only inside isolated components.
- Overlays use the top layer or a portal.
- Fix stacking contexts, don't escalate numbers.
- Layer order matches elevation.

## Examples

**Marketing site:** 23 z-index values from 1 to 99999. The mobile menu sat under a hero video because the hero had `transform` (new context). Fix: tokens for 7 layers, menu moved to a portal at `--z-overlay`, video wrapper `isolation: isolate`, and a lint rule. Three related bugs closed.

## Common Mistakes

- **9999 escalation.**
- **Ignoring stacking contexts** created by transform or opacity.
- **Modals rendered deep in the tree.**
- **Different layer orders per page.**

## When NOT to Use

- Canvas or WebGL rendering order.
- Native app view hierarchies.
- Visual depth styling — use `design-elevation-and-shadow-system`.
