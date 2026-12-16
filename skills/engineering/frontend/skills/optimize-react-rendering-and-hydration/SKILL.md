---
name: optimize-react-rendering-and-hydration
description: Use when a server-rendered React app shows hydration mismatch errors or a flash of wrong theme or content after load, renders stray 0 or NaN from conditionals, loses state when toggling hidden panels, renders long offscreen sections slowly, animates SVGs janky, or uses manual loading flags around transitions.
source: React documentation — hydrateRoot and hydration mismatches, suppressHydrationWarning, Activity, useTransition, preload/preinit resource APIs, "Conditional Rendering"; MDN — content-visibility, script defer/async, SVG transforms; web.dev — "content-visibility — the new CSS property that boosts your rendering performance" and "Animations guide"; vercel-labs/agent-skills vercel-react-best-practices rendering-* rules (MIT)
tags: [react, hydration, ssr, rendering-performance, content-visibility, conditional-rendering, theme-flicker]
related: [optimize-react-performance, prevent-unnecessary-react-rerenders, optimize-frontend-asset-loading, apply-reduced-motion, design-loading-states]
---

# Optimize React Rendering and Hydration

Make server HTML and the first client render agree, apply client-only values before paint without flicker, render conditionals explicitly, keep hidden UI alive cheaply, and let the browser skip work for offscreen and static content.

## Why This Is Best Practice

**Adopted by:** The React docs require the first client render to match server HTML and document `suppressHydrationWarning` as a narrow escape hatch; theme libraries widely used with Next.js (such as `next-themes`) set the theme with an inline script before hydration; React provides `Activity`, `useTransition`, and resource-preloading APIs; web.dev documents `content-visibility` for skipping offscreen rendering.
**Impact:** Hydration mismatches make React discard and re-render affected server HTML on the client, costing time and causing visible content swaps; reading `localStorage` in an effect causes a flash of incorrect theme on every load. A stray `0` from `count && <Badge/>` ships visible bugs (and crashes in React Native).
**Why best:** Disabling SSR for whole components or silencing every warning trades away performance and hides real bugs. These patterns keep SSR benefits while eliminating the mismatch at its source.

Sources: react.dev — hydrateRoot, suppressHydrationWarning, Activity, useTransition, preload; MDN — content-visibility, script; web.dev — content-visibility, Animations; vercel-labs/agent-skills vercel-react-best-practices

## Steps

### 1. Find mismatch sources

Search render paths for values that differ between server and client: `Date.now()`, `new Date().toLocaleString()`, `Math.random()`, `typeof window` branches, `localStorage`, `navigator`, user-agent sniffing, and locale/time-zone formatting.

### 2. Apply client-only state before paint

For values stored on the client (theme, density, sidebar collapsed), render a neutral server value and set the real one with a tiny inline `<script>` in the document head that runs before hydration and writes a class or data attribute on `<html>`. CSS then styles from that attribute — no effect-driven re-render, no flash.

### 3. Render client-only values after mount, or suppress narrowly

For values that legitimately differ (relative timestamps, "Good morning"), either render a stable placeholder on the server and fill in after mount, or add `suppressHydrationWarning` to that single element. Never put it on a wrapper to hide unknown mismatches.

### 4. Make conditionals explicit

`{items.length && <List/>}` renders `0` when empty. Use `items.length > 0 ? <List/> : null` or `!!items.length &&`. Guard `NaN` and empty strings the same way.

### 5. Keep hidden UI alive without re-mounting

For tabs, drawers, and back-navigation that toggle often, wrap content in `<Activity mode={visible ? 'visible' : 'hidden'}>` (where available) to preserve state and DOM while deprioritizing hidden updates, instead of unmounting and refetching or hiding with CSS that still re-renders.

### 6. Let the browser skip offscreen work

Apply `content-visibility: auto` with `contain-intrinsic-size` to long, independent sections (feed items, long article blocks). For thousands of rows, virtualize instead.

### 7. Hoist static JSX and reduce SVG cost

Move JSX that never changes (icons, decorative markup) to module constants so it isn't recreated each render. Reduce SVG path precision with an optimizer. Animate a wrapping `<div>` (`transform`, `opacity`) instead of the `<svg>` element so the browser can composite it.

### 8. Use transitions instead of manual loading flags

`const [isPending, startTransition] = useTransition()` keeps the old UI visible while new UI prepares and gives you `isPending` — no `setLoading(true)` / `finally setLoading(false)` dance and fewer renders.

### 9. Load critical resources early

Use React's `preload`/`preconnect`/`preinit` APIs (or framework equivalents) for fonts, hero images, and scripts discovered late; give non-critical `<script>` tags `defer` or `async`.

## Rules

- First client render equals server HTML.
- Client-stored preferences apply via a pre-hydration script, not an effect.
- `suppressHydrationWarning` only on the single element with a known, expected difference.
- Conditionals with numbers use explicit comparisons or ternaries.
- Long offscreen sections use `content-visibility` or virtualization.
- Transitions own their pending state.

## Examples

**Dark-mode flash:** The theme was read from `localStorage` in `useEffect`, so every load painted light first. An inline head script set `data-theme` on `<html>` before hydration; CSS used `[data-theme=dark]`. Flash and mismatch warning both disappeared.

**Order count badge:** `{cart.count && <Badge/>}` displayed "0" in the header for empty carts. Changed to `cart.count > 0 ? <Badge count={cart.count}/> : null`.

## Common Mistakes

- **Disabling SSR for a whole page** to silence one mismatch.
- **`suppressHydrationWarning` on `<body>`**, masking real bugs.
- **Formatting dates with the server's locale** and the client's time zone.
- **`content-visibility: auto` without an intrinsic size**, causing scrollbar jumps.
- **Animating the `<svg>` element itself** and losing compositing.

## When NOT to Use

- Purely client-rendered apps have no hydration step — use steps 4–9 only.
- Re-render frequency, not render cost, is the problem — use `prevent-unnecessary-react-rerenders`.
- Image, font, and third-party delivery strategy — use `optimize-frontend-asset-loading`.
