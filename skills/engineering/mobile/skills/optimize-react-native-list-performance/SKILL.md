---
name: optimize-react-native-list-performance
description: Use when a React Native feed, chat, search result, or catalog list drops frames, shows blank cells while scrolling, uses lots of memory, or re-renders every row on each keystroke — ScrollView with many children, inline renderItem objects and callbacks, whole objects passed to memoized rows, mapped data recreated every render, heavy rows, full-size images, or mixed row layouts in one list.
source: React Native documentation — "Optimizing FlatList Configuration" and "Performance Overview"; Shopify FlashList documentation (recycling, getItemType, estimated sizes); LegendList documentation; React documentation — memo; Expo Image documentation; vercel-labs/agent-skills vercel-react-native-skills list-performance-* rules (MIT)
tags: [react-native, list-virtualization, flashlist, scroll-performance, memoization, mobile-performance, image-optimization]
related: [audit-mobile-performance, prevent-unnecessary-react-rerenders, optimize-react-native-animations, design-offline-first]
---

# Optimize React Native List Performance

Render long lists with a recycling virtualizer, keep the data array and row props referentially stable, make each row cheap and primitive-propped, and load right-sized images — so scrolling stays at the display's frame rate and memory stays flat.

## Why This Is Best Practice

**Adopted by:** The React Native docs recommend virtualized lists over `ScrollView` for long content and document `FlatList` tuning (stable `renderItem`, `keyExtractor`, memoized rows, `getItemLayout`). Shopify built FlashList, which recycles row views and uses `getItemType` for heterogeneous rows; Vercel's React Native rules rank list performance as their most critical category.
**Impact:** A `ScrollView` mounts every child up front, so time-to-interactive and memory grow with item count. Unstable props make every visible row re-render on each parent update, and full-resolution images in rows are a common cause of memory pressure and dropped frames during fast scrolls.
**Why best:** Throwing `memo` at rows without fixing unstable inputs does nothing; switching libraries without fixing heavy rows only moves the jank. This sequence addresses mount cost, re-render cost, and per-row cost in order.

Sources: reactnative.dev — Optimizing FlatList Configuration, Performance; FlashList docs; LegendList docs; react.dev — memo; Expo Image docs; vercel-labs/agent-skills vercel-react-native-skills

## Steps

### 1. Measure on a release build

Profile on a low-end physical device in release mode with the Perf Monitor / React DevTools Profiler. Note JS and UI frame rates during fast scroll and which rows re-render.

### 2. Virtualize every list of unbounded length

Replace `ScrollView` + `.map()` with FlashList, LegendList, or `FlatList`. Provide a stable `keyExtractor` (ids, never indexes) and, for FlashList, an estimated item size.

### 3. Keep the data array stable

Don't `map`/`filter` data into new objects during render before passing it to the list — new references make the list treat every item as changed. Pass the source array and derive display values inside rows, or memoize the derived array on its real inputs.

### 4. Hoist renderItem and callbacks

Define `renderItem` outside the component or with `useCallback`. Don't create inline style objects, arrays, or closures per row in `renderItem`. Pass one stable handler from the list root (`onPressItem(id)`) instead of a new closure per row.

### 5. Pass primitives to memoized rows

Wrap rows in `memo` and give them primitive props (`id`, `title`, `price`) rather than the whole item object, so shallow comparison works. Pass only fields the row renders. Use context selectors inside rows for shared state like "selected id".

### 6. Keep rows light

Move formatting, sorting, and lookups out of rows (precompute or hoist `Intl` formatters to module scope). Avoid per-row effects, timers, and subscriptions. Defer secondary content (menus, heavy badges) until needed.

### 7. Declare item types for mixed layouts

When the list mixes headers, posts, ads, and separators, give each a type (`getItemType` in FlashList) so recycling reuses views of the same shape instead of re-laying out.

### 8. Load right-sized images

Request thumbnails sized for the row's pixel dimensions from your image CDN, use a caching image component (expo-image or equivalent) with placeholders, and never decode full-resolution originals in a list.

### 9. Re-measure

Repeat step 1 and compare frame rates, blank-cell frequency, and memory.

## Rules

- Lists of unknown length are always virtualized.
- Keys are stable ids.
- The data array changes only when the data changes.
- `renderItem` and row callbacks are stable; no inline objects per row.
- Rows are memoized and receive primitives.
- Images in rows are resized server-side and cached.

## Examples

**Domain search:** Typing re-created `domains = tlds.map(...)` with the keyword baked in, so all visible rows re-rendered each keystroke. Passing `tlds` unchanged and reading the keyword inside each row via a selector limited re-renders to the text field.

**Social feed:** Rows mixed text posts, image posts, and ads in a FlashList without item types; scroll stuttered as recycled cells re-laid out. Adding `getItemType` and 400px thumbnails from the CDN removed the stutter and halved memory in the profiler.

## Common Mistakes

- **`ScrollView` for "just 100 items"** that later becomes 5,000.
- **Index keys**, breaking recycling and state on insert.
- **`memo` rows with object or closure props**, which re-render anyway.
- **Formatting dates with a new `Intl.DateTimeFormat` per row.**
- **Full-resolution images** scaled down in the view.

## When NOT to Use

- Short, fixed lists (a settings screen with ten rows) — a plain `ScrollView` is fine.
- Jank from animations or gestures, not list rendering — use `optimize-react-native-animations`.
- App-wide startup, memory, or battery audits — use `audit-mobile-performance`.
