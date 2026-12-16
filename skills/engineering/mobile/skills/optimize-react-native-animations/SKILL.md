---
name: optimize-react-native-animations
description: Use when React Native animations, press feedback, or scroll-linked effects stutter or drop frames — animating width, height, or margins, storing scroll position in useState, press states driven from JavaScript, chained useAnimatedReaction setting other shared values, shared values storing visual output instead of state, or Reanimated code breaking under the React Compiler.
source: React Native Reanimated documentation — shared values, useDerivedValue, useAnimatedStyle, useAnimatedScrollHandler, interpolate, React Compiler support (get/set); React Native Gesture Handler documentation — Gesture.Tap, GestureDetector; React Native documentation — "Performance Overview" (JS thread vs UI thread); web.dev — "Animations guide" (compositor-only properties); vercel-labs/agent-skills vercel-react-native-skills animation-*, scroll-position-no-state, state-ground-truth, react-compiler-* rules (MIT)
tags: [react-native, reanimated, animation-performance, ui-thread, gestures, scroll-animations, react-compiler]
related: [optimize-react-native-list-performance, audit-mobile-performance, design-animation-system, apply-reduced-motion]
---

# Optimize React Native Animations

Run animations and gesture feedback on the UI thread with Reanimated and Gesture Handler, animate only transform and opacity, store real state (pressed, progress, open) and derive visuals from it, and keep high-frequency values like scroll offset out of React state.

## Why This Is Best Practice

**Adopted by:** The React Native performance docs explain that work on the JavaScript thread competes with rendering and that dropped JS frames make animations stutter; Reanimated (Software Mansion) runs worklets on the UI thread and is the de facto animation library, paired with Gesture Handler for native gestures. Animating compositor-friendly properties (`transform`, `opacity`) is standard guidance on web and native alike. Vercel's React Native rules encode these patterns.
**Impact:** Animating layout properties (`width`, `height`, `top`, margins) forces layout on every frame; `setState` on every scroll event re-renders the tree at scroll frequency. Both appear as dropped frames that users perceive as jank, especially on low-end Android devices.
**Why best:** Moving the same logic to `Animated` from core or to JS-driven timers keeps the JS thread in the loop. UI-thread worklets plus derived values remove the bridge from the per-frame path entirely.

Sources: Reanimated docs; Gesture Handler docs; reactnative.dev — Performance; web.dev — Animations guide; vercel-labs/agent-skills vercel-react-native-skills

## Steps

### 1. Find the thread that drops frames

Open the Perf Monitor on a release build and watch JS vs UI FPS during the animation. JS drops point to state updates or JS-driven animation; UI drops point to layout-heavy properties or overdraw.

### 2. Animate transform and opacity only

Replace animated `width`/`height`/`top`/`margin` with `transform: [{ scale }, { translateX }, { translateY }]` and `opacity`. For expand/collapse, measure once (`onLayout`) and animate a transform or use Reanimated layout animations rather than height every frame.

### 3. Store state, derive visuals

Shared values and `useState` should hold *what is true* (`pressed: 0|1`, `progress: 0..1`, `isOpen`), not *how it looks* (`scale`, `opacity`). Derive visuals with `interpolate` in `useAnimatedStyle` — one state can then drive scale, opacity, and color consistently and be read by other logic.

```ts
const pressed = useSharedValue(0)
const style = useAnimatedStyle(() => ({
  transform: [{ scale: interpolate(pressed.get(), [0, 1], [1, 0.96]) }],
}))
```

### 4. Derive with useDerivedValue

Compute dependent animated values with `useDerivedValue` instead of `useAnimatedReaction` that writes into another shared value — dependencies are tracked automatically and there's no imperative sync to get wrong.

### 5. Drive press feedback from gestures

For animated press states, use `GestureDetector` with `Gesture.Tap()` (`onBegin`/`onFinalize` set `pressed` on the UI thread) instead of `Pressable` callbacks that round-trip through JS. Call JS-side actions (navigation, analytics) with `runOnJS` from `onEnd`.

### 6. Keep scroll position out of React state

Never `setState` from `onScroll`. Use `useAnimatedScrollHandler` writing a shared value for scroll-linked effects (collapsing headers, parallax), or a ref for non-visual tracking. Derive booleans like "header collapsed" and update React state only when they flip.

### 7. Make shared values compiler-safe

With the React Compiler enabled, read and write shared values via `.get()` and `.set()` instead of `.value`, and destructure functions from hooks early in render so the compiler can keep references stable.

### 8. Respect reduced motion

Read the OS reduced-motion setting (Reanimated's `useReducedMotion` or `AccessibilityInfo`) and replace spatial motion with fades or instant changes.

## Rules

- Animated styles use transform and opacity, not layout properties.
- Shared values represent state; visuals are interpolated from it.
- Derived animated values use `useDerivedValue`.
- Press and gesture feedback runs on the UI thread.
- Scroll offset never lives in `useState`.
- Shared values use `.get()`/`.set()` when the React Compiler is on.
- Reduced-motion users get non-spatial alternatives.

## Examples

**Collapsing header:** `onScroll` called `setScrollY` at every frame, re-rendering the screen and dropping JS frames. A `useAnimatedScrollHandler` writing `scrollY` plus an `interpolate`d `translateY` and `opacity` on the header kept both threads at full frame rate.

**Card press:** A `Pressable` set `scale` state on press-in and press-out with visible lag. A `Gesture.Tap` toggling a `pressed` shared value, with scale and shadow opacity interpolated from it, gave immediate feedback.

## Common Mistakes

- **Animating `height` for accordions** every frame.
- **Storing `scale` or `opacity`** in shared values and syncing several of them by hand.
- **`useAnimatedReaction` chains** that write other shared values.
- **Reading `.value` during render**, which doesn't re-render and confuses the compiler.
- **Running navigation inside a worklet** without `runOnJS`.

## When NOT to Use

- Static UI with simple fades — `LayoutAnimation` or default transitions suffice.
- List rendering jank — use `optimize-react-native-list-performance`.
- Defining motion tokens and choreography — use `design-animation-system`.
