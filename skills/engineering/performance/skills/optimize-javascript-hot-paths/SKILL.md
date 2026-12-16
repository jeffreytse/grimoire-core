---
name: optimize-javascript-hot-paths
description: Use when profiling shows a JavaScript function, loop, scroll handler, or storage access on a hot path in browser or Node code — repeated array scans inside loops, chained filter/map passes over large arrays, sorting just to find a min or max, regexes rebuilt per call, interleaved DOM reads and writes, many duplicate global listeners, non-passive scroll handlers, or repeated localStorage parsing.
source: MDN — Map, Set, Array.prototype.flatMap, Array.prototype.toSorted, EventTarget.addEventListener (passive option), requestIdleCallback, Web Storage API; web.dev — "Avoid large, complex layouts and layout thrashing" and "Optimize long tasks"; Paul Lewis, "Rendering Performance" (web.dev); Robert Sedgewick & Kevin Wayne, "Algorithms" (4th ed., 2011); vercel-labs/agent-skills vercel-react-best-practices js-* and client-* rules (MIT)
tags: [javascript-performance, algorithmic-complexity, layout-thrashing, event-listeners, main-thread, micro-optimizations, web-storage]
related: [profile-web-vitals, audit-performance, prevent-unnecessary-react-rerenders, diagnose-memory-leak]
---

# Optimize JavaScript Hot Paths

Once profiling has located a hot function, apply a short list of proven fixes — better data structures, fewer passes, early exits, hoisted invariants, batched DOM access, shared passive listeners, cached storage reads, and idle-time scheduling — and re-measure each one.

## Why This Is Best Practice

**Adopted by:** web.dev's rendering-performance guidance (layout thrashing, long tasks) and MDN's documentation of `passive` listeners and `requestIdleCallback` are the standard references for main-thread work in browsers; choosing hash-based lookups over linear scans is textbook algorithm practice (Sedgewick & Wayne). Vercel's React rules collect these as their JavaScript performance category.
**Impact:** An `array.find` inside a loop is O(n·m); building a `Map` first makes it O(n+m). Interleaving `offsetHeight` reads with style writes forces a synchronous layout on every iteration. Non-passive `touchstart`/`wheel` listeners can make the browser wait for JavaScript before scrolling. These costs only matter on hot paths — which is why measurement comes first.
**Why best:** Rewriting hot code wholesale or moving it to a worker is costlier and riskier. These local fixes are behavior-preserving, reviewable, and target the specific cost the profiler shows.

Sources: MDN — Map, Set, flatMap, toSorted, addEventListener, requestIdleCallback, Web Storage; web.dev — Avoid layout thrashing, Optimize long tasks; Sedgewick & Wayne, *Algorithms* (2011); vercel-labs/agent-skills vercel-react-best-practices

## Steps

### 1. Confirm the hot path

Record a Performance profile (browser DevTools or `node --cpu-prof`) of the slow interaction. Only optimize functions with significant self time or that run inside long tasks. Write a micro-benchmark or timing check to compare before and after.

### 2. Replace repeated scans with indexes

- Repeated `array.find`/`includes` inside a loop → build a `Map`/`Set` once, then look up in O(1).
- Joining two lists by id → index one side by id first.

### 3. Reduce passes and allocations

- Combine chained `.filter().map().filter()` over large arrays into one loop, or use `flatMap` to map-and-filter in a single pass.
- Find min/max with a single loop, not `sort()[0]` (O(n) vs O(n log n), and `sort` mutates).
- Compare array lengths before element-by-element comparison; return early when the answer is known.

### 4. Hoist invariants

Move work that doesn't change per iteration or per call out of the hot path: `RegExp` literals and `new RegExp`, `Intl.NumberFormat`/`DateTimeFormat` instances, deep property lookups (`const items = state.cart.items`), and pure function results that repeat (memoize in a module-level `Map` keyed by input, with a size bound).

### 5. Batch DOM reads and writes

Read all layout values first, then write all style changes. Change styles by toggling a class or assigning `cssText`, not property by property interleaved with reads. Never read `offsetWidth`, `getBoundingClientRect`, or `scrollTop` in a loop that also writes styles.

### 6. Share and soften global listeners

Many components each adding `window` `resize`/`scroll`/`keydown` listeners multiplies work. Register one listener per event and fan out to subscribers (a shared store or a subscription hook). Mark `scroll`, `wheel`, and `touch*` listeners `{ passive: true }` unless they call `preventDefault()`.

### 7. Cache and version storage access

`localStorage`/`sessionStorage` reads are synchronous and parsing JSON is not free. Read once into memory, update the cache on write, and listen for the `storage` event for cross-tab changes. Store a version number with each persisted object and only the fields you need, so schema changes migrate cleanly instead of crashing on old shapes.

### 8. Defer non-critical work

Schedule analytics batching, prefetch decisions, and cache cleanup with `requestIdleCallback` (with a timeout, and a `setTimeout` fallback where unsupported) or break long loops into chunks that yield to the main thread.

### 9. Prefer non-mutating helpers for shared data

Use `toSorted`, `toReversed`, and `with` (or copy first) when the array is React state or shared — in-place `sort` on state is both a correctness bug and a source of missed updates.

## Rules

- Measure before and after every change.
- No linear lookups inside loops over large collections.
- One pass where one pass suffices.
- Invariants are hoisted out of loops and hot functions.
- DOM reads are batched before writes.
- Scroll and touch listeners are passive and deduplicated.
- Persisted client data is versioned and read once.

## Examples

**Order table render:** For each of 2,000 orders, `customers.find(c => c.id === o.customerId)` scanned 5,000 customers. Building `const byId = new Map(customers.map(c => [c.id, c]))` once removed the quadratic cost and the long task.

**Resize jank:** A layout routine looped over cards reading `offsetHeight` then setting `style.height`. Splitting into a read loop and a write loop removed forced layouts on every iteration.

## Common Mistakes

- **Micro-optimizing cold code** and hurting readability for no gain.
- **Unbounded memo caches** that become memory leaks.
- **Marking a listener passive** and then calling `preventDefault()` in it.
- **Parsing the same `localStorage` JSON** on every render.
- **Assuming engine behavior** without benchmarking in the target runtime.

## When NOT to Use

- No profile shows the code is hot — prefer clarity.
- Framework-level re-render storms — use `prevent-unnecessary-react-rerenders`.
- The bottleneck is network or bundle size — use `prevent-async-request-waterfalls` or `audit-bundle-size`.
