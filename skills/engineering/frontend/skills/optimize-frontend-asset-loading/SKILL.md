---
name: optimize-frontend-asset-loading
description: Use when a web page or app shell is slow to show content or shifts while loading — large images, invisible or swapping fonts, render-blocking CSS and JavaScript, heavy third-party scripts, long lists — and Core Web Vitals (LCP, CLS, INP) need to improve through how assets are delivered.
source: Google web.dev — Optimize LCP, Optimize CLS, Optimize INP, Image performance, Font best practices, Efficiently load third-party JavaScript; HTTP Archive, Web Almanac (2022–2024); Steve Souders, "High Performance Web Sites" (2007); ui-ux-pro-max-skill (nextlevelbuilder), MIT
tags: [web-performance, core-web-vitals, image-optimization, font-loading, lazy-loading, frontend]
related: [profile-web-vitals, audit-bundle-size, audit-performance, optimize-react-performance, design-loading-states]
---

# Optimize Frontend Asset Loading

Prioritize what the first screen needs and defer everything else: serve modern, correctly sized images with reserved space, load fonts without invisible text or shifts, inline or early-load critical CSS, split and defer JavaScript and third parties, and virtualize long lists.

## Why This Is Best Practice

**Adopted by:** Google's Core Web Vitals (LCP, CLS, INP) are used in search ranking and by performance teams industry-wide; web.dev's loading guides and Lighthouse audits codify these techniques. Frameworks (Next.js, Nuxt, Astro) build in image components, font optimization, and code splitting.
**Impact:** The Web Almanac reports images are the LCP element on most pages and that unsized images and web fonts are leading CLS causes. Google and Deloitte's "Milliseconds Make Millions" (2020) found a 0.1s mobile speed improvement increased retail conversions by about 8%. Third-party scripts often dominate main-thread time.
**Why best:** The alternatives — loading everything eagerly, or optimizing code micro-performance first — leave the biggest delays untouched. Asset prioritization targets what users wait for.

Sources: web.dev performance guides; HTTP Archive Web Almanac; Deloitte & Google, "Milliseconds Make Millions" (2020); Souders (2007); nextlevelbuilder/ui-ux-pro-max-skill quick reference §3

## Steps

### 1. Measure first

Field data (CrUX, RUM) and lab data (Lighthouse) for LCP, CLS, INP; identify the LCP element (`profile-web-vitals`).

### 2. Optimize images

AVIF/WebP with fallbacks; `srcset`/`sizes` for responsive sizes; explicit `width`/`height` or `aspect-ratio`; `fetchpriority="high"` and no lazy-loading on the LCP image; `loading="lazy"` below the fold.

### 3. Load fonts well

`font-display: swap` or `optional`; preload only the one or two critical fonts; subset; use `size-adjust`/fallback metrics to reduce shift; self-host where possible.

### 4. Unblock rendering

Inline critical above-the-fold CSS or load it early; defer non-critical CSS; `defer`/`async` scripts; split code by route and feature; dynamic-import heavy components (`audit-bundle-size`).

### 5. Contain third parties

Audit every third-party script; remove unused; load after interaction or idle; use facades for embeds (video, chat).

### 6. Keep interaction responsive

Reserve space for async content (skeletons); virtualize lists over ~50–100 items; debounce/throttle scroll and input handlers; keep main-thread tasks under 50ms; batch DOM reads then writes.

## Rules

- Measure with field data before and after.
- The LCP resource loads first and is never lazy.
- Every image and embed has reserved dimensions.
- Preload sparingly.
- Every third-party script must justify its cost.
- No long main-thread tasks during interaction.

## Examples

**Marketing site, LCP 4.2s, CLS 0.25:** Hero was a 2.4MB PNG lazy-loaded, fonts caused a swap shift, and a chat widget loaded at startup. Fixes: AVIF hero with srcset and `fetchpriority=high`, font fallback metrics, chat behind a facade loaded on click. Result: LCP 1.9s, CLS 0.02.

## Common Mistakes

- **Lazy-loading the hero image.**
- **Preloading every font weight.**
- **Missing image dimensions.**
- **Unaudited tag-manager scripts.**
- **Optimizing lab scores only.**

## When NOT to Use

- Server and API latency — profile the backend.
- React re-render problems — use `optimize-react-performance`.
- Native mobile apps — use `audit-mobile-performance`.
