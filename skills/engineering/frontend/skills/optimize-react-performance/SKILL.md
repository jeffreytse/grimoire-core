---
name: optimize-react-performance
description: Use when a React or Next.js app is slow — data fetched in sequential waterfalls, large client bundles from barrel imports, components re-rendering on every keystroke, hydration flicker, or heavy work blocking input — and you need to fix the highest-impact causes in order rather than sprinkling memo everywhere.
source: React documentation — "You Might Not Need an Effect," useMemo, useTransition, Suspense, React Compiler; Vercel Engineering, "React Best Practices" (vercel-labs/agent-skills, 2025); Next.js documentation — Data Fetching, Dynamic Imports, Optimizing; Kent C. Dodds, "Fix the slow render before you fix the re-render" (2019); ui-ux-pro-max-skill react-performance rules (nextlevelbuilder), MIT
tags: [react, nextjs, performance, rendering, bundle-size, data-fetching]
related: [optimize-frontend-asset-loading, audit-bundle-size, profile-web-vitals, design-component, design-caching-strategy]
---

# Optimize React Performance

Fix React performance in impact order: remove async waterfalls, shrink the client bundle, cache and minimize server work, then cut unnecessary re-renders and expensive renders — measuring with the React Profiler and Web Vitals at each step.

## Why This Is Best Practice

**Adopted by:** Vercel's React best-practice rules for agents rank waterfalls and bundle size above re-render optimizations; the React team's documentation recommends removing unnecessary Effects, using transitions for non-urgent updates, and relying on the React Compiler for memoization. Next.js builds in route splitting, server components, and request deduplication.
**Impact:** Sequential awaits multiply latency — three 200ms requests in series cost 600ms versus about 200ms in parallel. Barrel-file imports can pull entire libraries into client bundles. Re-render fixes typically save milliseconds per interaction; waterfall and bundle fixes save hundreds of milliseconds to seconds, which is why order matters.
**Why best:** The alternatives — wrapping everything in `memo`/`useMemo`, or optimizing without profiling — add complexity for little gain. Impact-ordered, measured fixes deliver most of the improvement first.

Sources: react.dev documentation; Vercel, vercel-labs/agent-skills react-best-practices (2025); Next.js documentation; Dodds, kentcdodds.com (2019); nextlevelbuilder/ui-ux-pro-max-skill react-performance dataset

## Steps

### 1. Measure

React DevTools Profiler, Web Vitals (INP, LCP), network waterfall, and bundle analyzer. Identify the slowest user-visible interaction or load.

### 2. Eliminate waterfalls (critical)

Start independent requests together (`Promise.all`); move awaits to where data is used; fetch in parallel on the server; stream with Suspense boundaries instead of blocking the whole page.

### 3. Shrink the client bundle (critical)

Import from specific module paths instead of barrel files; dynamic-import heavy, below-the-fold, or conditional components; load third-party code after interaction; preload on intent (hover/focus).

### 4. Optimize server work

Deduplicate per-request fetches (`React.cache`), cache across requests where safe, minimize data serialized to the client, run non-blocking work after the response.

### 5. Reduce unnecessary re-renders

Derive state instead of syncing with Effects; use functional `setState` and lazy initial state; narrow effect dependencies; keep state close to where it's used; memoize expensive child trees (or rely on React Compiler); use `startTransition`/`useDeferredValue` for non-urgent updates.

### 6. Speed up rendering itself

Virtualize long lists; `content-visibility: auto` for offscreen sections; hoist static JSX; avoid hydration mismatches that cause flicker; move heavy computation off the main thread; use Map/Set lookups instead of repeated array scans.

## Rules

- Profile before optimizing.
- Waterfalls and bundle size before re-renders.
- Don't add `memo` without a measured cause.
- Derive, don't synchronize, state.
- Keep urgent input updates fast; defer the rest.

## Examples

**Dashboard page, 3.5s to interactive:** Profiler and network show three sequential fetches and a 900KB chart library imported via a barrel file. Fixes: parallel fetches with Suspense streaming per widget, dynamic import of the chart library, and `useDeferredValue` for the filter input. Load drops to 1.4s and typing no longer lags.

## Common Mistakes

- **Memo everywhere** without profiling.
- **Effects that copy props to state.**
- **Awaiting in sequence** by habit.
- **Barrel imports** of icon and utility libraries.
- **Rendering 10,000 rows.**

## When NOT to Use

- Non-React frameworks — use framework-specific guidance.
- Image, font, and third-party loading — use `optimize-frontend-asset-loading`.
- Backend latency — profile the server and database.
