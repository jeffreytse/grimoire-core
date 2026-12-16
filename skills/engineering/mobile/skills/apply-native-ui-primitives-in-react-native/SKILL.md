---
name: apply-native-ui-primitives-in-react-native
description: Use when building React Native or Expo screens and reaching for JavaScript re-implementations of platform UI — JS stack or tab navigators, JS bottom sheets, custom dropdown menus, TouchableOpacity, manual safe-area padding, measure() calls, runtime font loading — or when the app crashes on bare strings outside Text or on falsy && conditionals.
source: React Navigation documentation — Native Stack Navigator, native bottom tabs; Expo Router documentation — native tabs, Stack; React Native documentation — Pressable, Modal (presentationStyle), ScrollView contentInsetAdjustmentBehavior and contentInset, onLayout, Text; Apple Human Interface Guidelines — sheets, menus, navigation; Material Design 3 — navigation and menus; Expo documentation — expo-font config plugin, expo-image; vercel-labs/agent-skills vercel-react-native-skills navigation-*, ui-*, rendering-*, fonts-* rules (MIT)
tags: [react-native, expo, native-navigation, platform-conventions, mobile-ui, accessibility, crash-prevention]
related: [apply-platform-design-conventions, design-app-navigation-behavior, optimize-react-native-animations, optimize-react-native-list-performance, design-mobile-project-structure]
---

# Apply Native UI Primitives in React Native

Prefer the platform's own navigators, sheets, menus, pressables, safe-area handling, and build-time assets over JavaScript look-alikes, and follow React Native's rendering rules for text and conditionals — so screens feel native, stay accessible, and don't crash.

## Why This Is Best Practice

**Adopted by:** React Navigation recommends the native stack (backed by `UINavigationController` and Android fragments) for platform-native transitions and performance; Expo Router builds on it and offers native tabs. Apple's HIG and Material Design define sheet, menu, and navigation behaviors users already know. React Native's own docs position `Pressable` as the modern touch primitive and document `contentInsetAdjustmentBehavior` for automatic safe-area insets. Vercel's React Native rules codify these choices.
**Impact:** Native components bring platform gestures (swipe-back, sheet detents), VoiceOver/TalkBack semantics, and system animations for free. JS re-implementations must replicate each of these and usually miss some. In React Native, a bare string outside `<Text>` or a `0` rendered by `count && <View/>` throws at runtime rather than displaying a glitch.
**Why best:** Custom JS components are justified only when the design truly cannot be expressed natively; defaulting to native primitives reduces code, bugs, and accessibility gaps.

Sources: reactnavigation.org — Native Stack; docs.expo.dev — Expo Router, expo-font, expo-image; reactnative.dev — Pressable, Modal, ScrollView, Text, onLayout; Apple HIG; Material Design 3; vercel-labs/agent-skills vercel-react-native-skills

## Steps

### 1. Use native navigators

Use the native stack for push/pop flows and native tabs where your navigation library supports them. Use JS stack/tab navigators only for custom transitions the native ones cannot provide.

### 2. Use native sheets and modals

For bottom sheets and forms, use `<Modal presentationStyle="formSheet">` or your navigator's native form-sheet presentation before a JS bottom-sheet library. Native sheets give swipe-to-dismiss, detents, and accessibility focus management.

### 3. Use native menus

For dropdowns and long-press context menus, use a native-menu wrapper (UIMenu / Android popup) rather than an absolutely positioned JS list. Users get platform styling, haptics, and screen-reader support.

### 4. Use Pressable for touch

Prefer `Pressable` (or a gesture-handler tap for animated feedback) over the legacy `Touchable*` components. Give every pressable `accessibilityRole` and an `accessibilityLabel` when it has no text, and a hit area of at least 44×44 pt / 48×48 dp (`hitSlop`).

### 5. Let the platform handle insets

On scroll views, set `contentInsetAdjustmentBehavior="automatic"` instead of hand-adding safe-area padding. For dynamic headers or keyboards, adjust `contentInset`/`scrollIndicatorInsets` rather than changing padding, which forces layout.

### 6. Measure with onLayout

Read sizes via `onLayout` (or the synchronous layout APIs in the New Architecture) instead of calling `measure()` after mount, which costs an extra round trip and render.

### 7. Load assets at build time

Embed custom fonts with the font config plugin so they're available at launch instead of loading them with an async hook and blocking the first render. Use a caching image component (expo-image or equivalent) with placeholders for remote images, and a native image viewer for galleries and lightboxes.

### 8. Style with the platform in mind

Use `StyleSheet.create` or a compiled utility system (NativeWind); use `gap` on the parent for spacing between children and `padding` for space within; on iOS pair `borderRadius` with `borderCurve: 'continuous'` for system-style corners.

### 9. Follow React Native's rendering rules

Wrap every string in `<Text>` — bare text inside `<View>` throws. Never use `&&` with possibly falsy non-boolean values (`0`, `''`): use a ternary or `!!value &&`, because a rendered `0` outside `<Text>` crashes.

### 10. Verify on both platforms with a screen reader

Test each screen on iOS and Android with VoiceOver and TalkBack, large text, and the gesture navigation each platform uses.

## Rules

- Native navigators, sheets, and menus by default; JS versions need a reason.
- `Pressable` with accessibility role, label, and adequate hit area.
- Safe areas via inset behavior, not hardcoded padding.
- Fonts embedded at build time.
- All text inside `<Text>`; no falsy `&&` rendering.
- Every screen checked on both platforms with assistive tech.

## Examples

**Filter sheet:** A JS bottom sheet lacked swipe-down dismissal on Android and trapped VoiceOver focus. Replacing it with a native form-sheet modal fixed both and removed a dependency.

**Crash in production:** `{unread && <Badge count={unread} />}` rendered `0` inside a `View` when unread was zero, crashing the inbox. Changed to `unread > 0 ? <Badge count={unread} /> : null`.

## Common Mistakes

- **Custom dropdowns** that ignore keyboard, screen reader, and screen edges.
- **Hardcoded top padding** for the notch that breaks on other devices.
- **Async font loading** that delays the splash screen or flashes fallback fonts.
- **Testing only on iOS simulators**, missing Android back behavior.
- **Using `TouchableOpacity`** with no accessibility role.

## When NOT to Use

- Highly branded, cross-platform-identical UI that the design system explicitly requires and that native components cannot express — build custom, and budget for accessibility work.
- Platform design principles in general (not React Native specifics) — use `apply-platform-design-conventions`.
- Folder layout and design-system import structure — use `design-mobile-project-structure`.
