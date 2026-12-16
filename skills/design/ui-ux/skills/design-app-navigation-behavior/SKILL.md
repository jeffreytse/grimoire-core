---
name: design-app-navigation-behavior
description: Use when an app's navigation structure exists but its behavior frustrates users — back jumps to the wrong place or home, scroll position and filters are lost, screens can't be linked or shared, the current location isn't shown, or badges and modals hijack the flow.
source: Apple Human Interface Guidelines — Navigation, Tab bars, Modality; Material Design 3 — Navigation bar, Navigation rail, Predictive back, Adaptive layouts; Android Developers, "Principles of navigation"; W3C WCAG 2.2 SC 2.4.3, 2.4.8; ui-ux-pro-max-skill (nextlevelbuilder), MIT
tags: [navigation, back-navigation, deep-linking, state-preservation, mobile-ux, information-architecture]
related: [design-navigation-patterns, apply-predictable-navigation, apply-platform-design-conventions, apply-focus-management, design-information-architecture]
---

# Design App Navigation Behavior

Make navigation behave predictably: back always returns to the previous place with its state intact, every key screen has a URL or deep link, the current location is always shown, top-level navigation stays reachable, and modals are used for focused tasks rather than primary flows.

## Why This Is Best Practice

**Adopted by:** Android's "Principles of navigation" define a fixed start destination, a back stack that mirrors user history, and deep links that build a realistic stack; Apple's HIG defines tab-bar persistence and modality rules; Material 3 specifies navigation bar (3–5 destinations), rail, and drawer use by window size, plus predictive back. WCAG requires meaningful focus order and location cues.
**Impact:** Broken back behavior and lost state are frequent causes of negative app-store reviews and support tickets; NN/g research identifies "Back" as one of the most-used navigation features on the web. Deep links enable sharing, notifications, and marketing attribution; adaptive navigation keeps large-screen layouts usable.
**Why best:** The alternatives — custom stacks that reset, modal-heavy flows, or unshareable screens — trap users and break integrations. Predictable behavior lets users explore without fear of losing their place.

Sources: Android Developers, "Principles of navigation"; Apple HIG; Material Design 3; WCAG 2.2; Nielsen, NN/g on Back button usage; nextlevelbuilder/ui-ux-pro-max-skill quick reference §9

## Steps

### 1. Define the start destination and back stack rules

Back returns to the previous screen; never silently reset the stack or jump home. Up (in-app) moves up the hierarchy; system back follows history.

### 2. Preserve state

Restore scroll position, filters, tab selection, and form input when returning. Keep each bottom tab's own stack.

### 3. Make key screens linkable

Every important screen has a URL or deep link; opening a deep link builds a sensible back stack (detail → list → home).

### 4. Show where the user is

Highlight the active nav item; show titles; use breadcrumbs on web for 3+ level hierarchies.

### 5. Keep primary navigation reachable

Bottom nav for 3–5 top-level destinations with icon + label; sidebar/rail on large screens (≥ ~1024px); don't hide core navigation deep in flows; don't mix tab bar, sidebar, and bottom nav at the same level.

### 6. Use modals and badges with restraint

Modals for short, self-contained tasks with a clear close (and swipe-down on mobile); never for primary navigation. Badges only for actionable counts; clear after visit. Separate destructive items (log out, delete account) from regular nav. After route changes on web, move focus to the main content (`apply-focus-management`).

## Rules

- Back never surprises.
- State survives navigation.
- Every key screen is deep-linkable.
- Current location is always visible.
- Primary navigation stays reachable and consistent in placement.
- Modals are for tasks, not destinations.

## Examples

**Shopping app:** A user filters "running shoes, size 42," scrolls to item 30, opens a product, and goes back — the list returns to item 30 with filters intact. A shared product link opens the product with Back leading to its category, not out of the app. The cart badge shows item count and clears when viewed.

## Common Mistakes

- **Back to home** from deep screens.
- **Lost filters and scroll.**
- **Unlinkable screens** in SPAs.
- **Modal stacks** for primary flows.
- **Icon-only bottom nav** with more than five items.

## When NOT to Use

- Choosing the navigation pattern itself — use `design-navigation-patterns`.
- Content grouping and labeling — use `design-information-architecture`.
- Single-screen tools with no navigation.
