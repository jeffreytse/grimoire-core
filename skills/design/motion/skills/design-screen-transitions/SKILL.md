---
name: design-screen-transitions
description: Use when designing how screens, sheets, modals, and content change — navigation pushes, tab switches, expanding cards, list updates — and transitions snap, disorient, block input, go in inconsistent directions, or ignore where the user came from.
source: Material Design 3 — Motion and transition patterns (container transform, shared axis, fade through, fade); Apple Human Interface Guidelines — Motion; Apple WWDC 2018 "Designing Fluid Interfaces"; Chang & Ungar, "Animation — From Cartoons to the User Interface," UIST (1993); ui-ux-pro-max-skill (nextlevelbuilder), MIT
tags: [screen-transitions, motion-design, spatial-continuity, shared-element, interruptible-animation, navigation]
related: [apply-motion-design, apply-easing-and-timing, design-animation-system, apply-reduced-motion, design-app-navigation-behavior]
---

# Design Screen Transitions

Choose a transition pattern from the relationship between the two states — parent-child, peer, unrelated, or overlay — keep direction consistent with navigation, animate from the trigger's location, keep animations interruptible and non-blocking, and provide reduced-motion alternatives.

## Why This Is Best Practice

**Adopted by:** Material Design 3 defines four transition patterns (container transform, shared axis, fade through, fade) mapped to element relationships; Apple's HIG and "Designing Fluid Interfaces" emphasize spatial continuity, interruptibility, and gesture-driven motion. Platform frameworks provide shared-element transitions (Android, SwiftUI matchedGeometryEffect, View Transitions API on the web).
**Impact:** Chang & Ungar showed animation helps users maintain object constancy and understand changes. Apple's fluid-interface guidance notes that responsiveness and interruptibility make interfaces feel direct; blocking animations make apps feel slow. Inconsistent directions disorient users about where they are in the hierarchy.
**Why best:** The alternatives — instant cuts everywhere, or decorative transitions chosen per screen — lose spatial context or add confusion and delay. Relationship-based patterns explain the change while staying fast.

Sources: Material Design 3 Motion; Apple HIG Motion; Apple WWDC 2018 session 803; Chang & Ungar, UIST (1993); nextlevelbuilder/ui-ux-pro-max-skill quick reference §7

## Steps

### 1. Classify the relationship

| Relationship | Pattern |
|--------------|---------|
| Element expands into its detail (card → page) | Container transform / shared element |
| Peers in sequence (steps, tabs with order) | Shared axis (X for horizontal, Y for vertical, Z for depth) |
| Unrelated destinations (bottom-nav tabs) | Fade through |
| Overlay (dialog, sheet, menu) | Fade + scale from trigger, or slide from edge |
| Content replaced in same container | Crossfade |

### 2. Keep direction meaningful

Forward/deeper moves left or up; back moves right or down; consistent across the app; mirrored in RTL.

### 3. Start from the source

Sheets and modals emerge from their trigger or the edge they belong to; dismiss back toward it.

### 4. Time and ease from tokens

Use shared motion tokens (`apply-easing-and-timing`): decelerate on enter, accelerate on exit, exits ~60–70% of enter duration; stagger list items ~30–50ms; animate transform and opacity only.

### 5. Keep it interruptible

User input cancels or redirects in-progress animations; UI never waits for an animation to finish; gestures track the finger in real time; rapid state changes set the final state explicitly.

### 6. Provide reduced-motion versions

With reduced motion, replace slides and scales with fades or instant changes (`apply-reduced-motion`).

## Rules

- Pattern follows relationship.
- Direction follows hierarchy.
- Transitions originate from their trigger.
- Never block input; always interruptible.
- Transform/opacity only; no layout-thrashing animation.
- Reduced-motion alternative for every transition.

## Examples

**Photo app:** Tapping a thumbnail expands it into the full-screen viewer (shared element); swipe-down shrinks it back into the grid at its position, tracking the finger. Bottom-tab switches use fade-through. With reduced motion, both become 150ms crossfades.

## Common Mistakes

- **Same slide for everything,** including unrelated tabs.
- **Backwards directions** on back navigation.
- **Modals appearing from nowhere.**
- **Blocking taps** until animation ends.
- **Animating width/height/top** causing jank.

## When NOT to Use

- Defining motion tokens — use `design-animation-system`.
- Micro-interactions on single controls — use `apply-motion-design`.
- Marketing scroll storytelling — treat separately with performance budgets.
