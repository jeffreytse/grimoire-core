---
name: apply-react-view-transitions
description: Use when adding page transitions, shared-element morphs, enter/exit, list-reorder, Suspense-reveal, or directional forward/back animations to a React or Next.js app with the native View Transitions API and React's ViewTransition component — or when such transitions silently don't fire, crossfade unrelated content, or flicker.
source: W3C, "CSS View Transitions Module Level 1 and Level 2" (CSS Working Group drafts); MDN — View Transition API, document.startViewTransition, ::view-transition pseudo-elements; React documentation — ViewTransition, addTransitionType, startTransition; Next.js documentation — view transitions support; Chrome for Developers, "Smooth transitions with the View Transition API"; vercel-labs/agent-skills vercel-react-view-transitions (MIT)
tags: [view-transitions, react, page-transitions, shared-element-transition, animation, nextjs, progressive-enhancement]
related: [design-screen-transitions, apply-reduced-motion, design-animation-system, optimize-react-rendering-and-hydration]
---

# Apply React View Transitions

Declare what animates with `<ViewTransition>` boundaries, trigger animations only through transitions (`startTransition`, `useDeferredValue`, Suspense), tag navigations with transition types to pick direction, and style the browser's snapshot pseudo-elements in CSS — so every animation communicates continuity and unsupported browsers simply skip it.

## Why This Is Best Practice

**Adopted by:** The View Transitions API is a W3C CSS Working Group specification implemented in Chromium, Safari, and Firefox; React exposes it through `<ViewTransition>` and `addTransitionType`, and Next.js supports it in the App Router. Vercel documents these patterns as its view-transition skill for agents.
**Impact:** Native view transitions animate DOM snapshots on the compositor without a JavaScript animation library and without keeping two DOM trees mounted, and degrade gracefully: browsers without support just apply the update.
**Why best:** Hand-rolled route animations with animation libraries must keep old and new trees alive, coordinate unmounts, and fight Suspense. React's integration ties animations to the same transitions that already drive navigation and data loading. Calling `document.startViewTransition` yourself in a React app bypasses React's scheduling — let React call it.

Sources: W3C CSS View Transitions; MDN View Transition API; react.dev — ViewTransition, addTransitionType; Next.js docs; developer.chrome.com — View Transition API; vercel-labs/agent-skills vercel-react-view-transitions

## Steps

### 1. Check availability

Confirm the installed React version exports `ViewTransition` and `addTransitionType` (check the React docs and release notes for your version — these shipped first in canary/experimental). In Next.js App Router, use the React bundled with Next; don't install a separate canary React.

### 2. Audit what should animate

For each candidate, state what it communicates. Implement, in priority order, every pattern the app has a use for:

| Pattern | Communicates |
|---------|--------------|
| Shared element (`name`) | Same thing, going deeper |
| Suspense reveal | Data arrived |
| List identity (per-item `key`) | Same items, new order |
| Enter/exit | Something appeared or left |
| Route change | Going to a new place |

If you can't say what an animation communicates, don't add it.

### 3. Place boundaries correctly

`<ViewTransition>` must come before any DOM node in its subtree to get enter/exit — don't wrap it in a `<div>`. Put route-level boundaries in pages, not in a layout around `{children}`.

### 4. Trigger through transitions only

Only updates inside `startTransition`, `useDeferredValue`, or Suspense reveals animate. Plain `setState` and `flushSync` don't.

### 5. Choose animation by navigation type

Tag navigations: `startTransition(() => { addTransitionType('nav-forward'); router.push(url) })`. Map types to classes with a `default`:

```tsx
<ViewTransition
  enter={{ 'nav-forward': 'slide-from-right', 'nav-back': 'slide-from-left', default: 'none' }}
  exit={{ 'nav-forward': 'slide-to-left', 'nav-back': 'slide-to-right', default: 'none' }}
  default="none">
  {page}
</ViewTransition>
```

Use directional slides only for hierarchical (list → detail) or ordered (prev/next) navigation; lateral tab switches get a fade or nothing. Background revalidation gets `default="none"`.

### 6. Wire shared elements

Give the source and destination the same globally unique `name` (`photo-${id}`) in the same transition. In lists, nest two boundaries: an outer keyed one for list identity and an inner named one for the morph. Don't pair a fade-out page exit with a shared morph — the source dissolves while morphing.

### 7. Style the pseudo-elements in CSS

Define classes targeting `::view-transition-old(.cls)`, `::view-transition-new(.cls)`, and `::view-transition-group(.cls)`. Animate `transform` and `opacity`, keep durations short, and wrap motion in `@media (prefers-reduced-motion: no-preference)` with a crossfade or no animation otherwise.

### 8. Test every path

Test forward links, back links, browser back/forward (which carry no transition types, so typed maps fall back to `default`), Suspense fallbacks, rapid repeated clicks (updates batch), and an unsupported browser.

## Rules

- Every boundary communicates a relationship; otherwise none.
- Boundaries sit above DOM nodes and in pages, not layouts.
- Animate only via transitions; never call `startViewTransition` directly in React.
- Type-keyed maps always include `default`.
- Shared-element names are unique per mounted instance.
- Reduced-motion users get no spatial motion.

## Examples

**Gallery → photo detail:** Thumbnails got a `<ViewTransition share="morph">` named `photo-<id>` inside a keyed list boundary; the detail page used the same name. Links added `nav-forward`; the back button used `router.push` with `nav-back`. The thumbnail now grows into the hero image and returns on back.

**Morph silently not firing:** A boundary had `default="none"` and no `share` prop, so `share` resolved to none. Adding `share="morph"` fixed it.

## Common Mistakes

- **Wrapping the VT in a `div`**, which disables enter/exit.
- **Directional slides on tab switches**, implying false depth.
- **Duplicate names** when a reusable card renders in a modal and a page at once.
- **Expecting types on Suspense reveals** — they run in a separate transition; use plain string props.
- **Long reveal animations** — the transition overlay blocks scrolling while it runs.

## When NOT to Use

- Deciding which transitions a product should have and their motion language — use `design-screen-transitions` first.
- Frameworks without React's integration — use the browser API directly per MDN.
- Gesture-driven, interruptible, physics-based motion (drag-to-dismiss) — use an animation library.
