---
name: prevent-unnecessary-react-rerenders
description: Use when React components re-render or re-run effects more than they should — typing lags, effects copy props into state, callbacks change identity every render, components subscribe to state they only read in handlers, components are defined inside other components, memo is defeated by default object props, or app initialization runs twice — and you need targeted fixes rather than memo everywhere.
source: React documentation — "You Might Not Need an Effect", "Separating Events from Effects" (useEffectEvent), useState (updater functions, lazy initializer), useMemo, memo, useTransition, useDeferredValue, useRef, React Compiler; Dan Abramov, "Before You memo()" (overreacted.io, 2021); vercel-labs/agent-skills vercel-react-best-practices rerender-* and advanced-* rules and react-native-skills react-state-* rules (MIT)
tags: [react, re-renders, hooks, useeffect, memoization, derived-state, transitions]
related: [optimize-react-performance, refactor-boolean-prop-components-to-composition, profile-web-vitals, design-component]
---

# Prevent Unnecessary React Re-renders

Keep renders and effects proportional to real changes: derive instead of syncing state, put interaction logic in event handlers, subscribe only to what a component displays, keep callbacks and dependencies stable, and mark non-urgent updates as transitions — measuring with the Profiler before adding memoization.

## Why This Is Best Practice

**Adopted by:** The React team's documentation ("You Might Not Need an Effect", "Separating Events from Effects") recommends deriving values during render, handling interactions in event handlers, and using updater functions, lazy initializers, and transitions; the React Compiler automates much of the memoization these rules require. Vercel's React and React Native rule sets encode the same patterns for AI agents.
**Impact:** Effects that sync state cause an extra render pass and can show stale values for a frame; components defined inside components remount and lose state on every parent render; urgent input blocked by expensive renders shows up directly as poor Interaction to Next Paint.
**Why best:** Blanket `memo`/`useMemo` adds comparison cost and complexity while leaving the root cause (bad state shape, effects as event handlers) in place. Fixing state shape and update boundaries removes renders entirely.

Sources: react.dev — You Might Not Need an Effect, Separating Events from Effects, useState, useMemo, memo, useTransition, useDeferredValue, useEffectEvent, React Compiler; Abramov, "Before You memo()" (2021); vercel-labs/agent-skills

## Steps

### 1. Profile first

Record the slow interaction in the React DevTools Profiler with "why did this render" enabled. Note which components re-render and why (props, state, context, parent).

### 2. Derive, don't synchronize

If a value can be computed from props or state, compute it during render. Delete `useEffect(() => setFullName(first + ' ' + last), [first, last])`. For a prop-driven default the user may override, store only the user's choice: `const [picked, setPicked] = useState<T | undefined>()`; `const value = picked ?? propDefault`.

### 3. Put interaction logic in event handlers

Side effects caused by a user action (submit, analytics, toast) belong in the handler, not in an effect watching a state flag. Effects are for synchronizing with external systems.

### 4. Subscribe to the minimum

- Don't subscribe to state (store selectors, search params, context) that is only read inside a callback — read it at call time instead.
- Subscribe to derived booleans (`isWide = width > 768`) rather than raw, fast-changing values.
- Split large contexts or use selectors so consumers re-render only on the slice they use.

### 5. Keep identities and dependencies stable

- Use functional updates (`setItems(prev => [...prev, x])`) so callbacks don't depend on current state.
- Depend on primitives (`user.id`), not objects, in effect and memo dependency arrays.
- Split a hook that computes independent things into separate `useMemo`s so one dependency doesn't recompute all.
- For an effect that calls the latest callback without re-subscribing, use `useEffectEvent` (or a ref holding the latest handler) — and never list the Effect Event in the dependency array.
- Hoist default object/array props of memoized components to module constants; `({ items = [] })` creates a new array every render and defeats `memo`.

### 6. Never define components inside components

A component declared in another component's body is a new type every render, so React unmounts and remounts it, losing state and focus. Declare it at module level and pass props.

### 7. Initialize once

Pass expensive initial values as a function: `useState(() => parse(raw))`. App-wide one-time setup (auth check, SDK init) goes in the entry module or behind a module-level guard, not in a component's mount effect, which runs twice in Strict Mode and on every remount.

### 8. Use refs for values that shouldn't render

Fast-changing values that don't affect output (scroll offset, pointer position, timers, latest props for a callback) go in `useRef`.

### 9. Separate urgent from non-urgent updates

Wrap expensive, non-urgent state updates in `startTransition`, or render an expensive derived view from `useDeferredValue(query)`, so typing stays responsive. Prefer `useTransition`'s `isPending` over hand-managed loading flags for transitions.

### 10. Memoize only what profiling justifies

Extract an expensive subtree into a `memo` component so the parent can bail out early; skip `useMemo` around cheap expressions that return primitives. If the React Compiler is enabled, rely on it and keep code idiomatic.

## Rules

- No effect that only sets state derived from props or state.
- User-caused side effects run in event handlers.
- Components subscribe to the narrowest value they render.
- Dependency arrays hold primitives; Effect Events are never dependencies.
- Components are declared at module scope.
- Expensive initial state uses a lazy initializer; global init runs once per app load.
- `memo`/`useMemo` only with a measured cause.

## Examples

**Search page lag:** Each keystroke re-filtered 5,000 rows synchronously. `const deferred = useDeferredValue(query)` drove the list while the input used `query`; the list was a `memo` component. Typing became smooth and the list caught up a moment later.

**Effect chain:** `useEffect` copied `props.items` into `filtered` state, then another effect recomputed `total`. Both were replaced by render-time calculations, removing two extra renders per change and a frame of stale totals.

## Common Mistakes

- **Wrapping everything in `useCallback`/`useMemo`** without profiling.
- **Copying props into state** and losing updates when the prop changes.
- **Effects triggered by "submitted" flags** that re-fire on remount.
- **Inline child component definitions** that remount on every keystroke.
- **Object dependencies** that change identity every render.
- **Storing scroll or mouse position in state.**

## When NOT to Use

- Slowness comes from network waterfalls or bundle size — fix those first with `prevent-async-request-waterfalls` and `optimize-client-bundle-imports`.
- A single render is slow because of DOM size — virtualize or use `optimize-react-rendering-and-hydration`.
- Projects with the React Compiler enabled need far less manual memoization — apply steps 2–9, skip most of step 10.
