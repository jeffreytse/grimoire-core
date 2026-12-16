---
name: design-touch-interactions
description: Use when designing or reviewing touch UI for phones and tablets — buttons, list rows, swipe actions, drag, gestures — and taps are missed, gestures conflict with the system or each other, presses give no feedback, or controls sit under the notch or gesture bar.
source: Apple Human Interface Guidelines — Gestures, Layout, Playing haptics; Material Design 3 — Accessibility (touch targets) and States; W3C WCAG 2.2 SC 2.5.5, 2.5.7, 2.5.8; Steven Hoober, "How Do Users Really Hold Mobile Devices?" UXmatters (2013); ui-ux-pro-max-skill (nextlevelbuilder), MIT
tags: [touch-targets, gestures, mobile-ux, haptics, safe-area, interaction-design]
related: [apply-fitts-law, apply-pointer-accessibility, apply-platform-design-conventions, design-component-state-matrix, design-spacing-and-layout-scale]
---

# Design Touch Interactions

Size and space touch targets for fingers, give immediate visible feedback on every press, use standard gestures with visible alternatives, keep primary controls away from system gesture zones, and add thresholds so drags and swipes are deliberate.

## Why This Is Best Practice

**Adopted by:** Apple's HIG sets a 44×44pt minimum hit target; Material Design sets 48×48dp; WCAG 2.2 adds 24×24 CSS px (AA) for web pointer targets and requires single-pointer alternatives to dragging. iOS and Android both reserve edge gestures (back swipe, home indicator, Control Center) that apps must not block.
**Impact:** Hoober's field study of 1,333 people found most phone use is one-handed or cradled with the thumb as the pointer, making small or edge targets error-prone. MIT Touch Lab measured average fingertip width at roughly 10–14mm, larger than many icons. Missed taps and gesture conflicts are among the most common mobile usability complaints in platform reviews.
**Why best:** The alternatives — desktop-sized targets, hover-dependent actions, or custom gestures without visible controls — fail for touch users and people with motor impairments. Platform-sized targets and standard gestures match user expectations and accessibility requirements.

Sources: Apple HIG; Material Design 3; WCAG 2.2; Hoober, UXmatters (Feb 2013); Dandekar, Raju & Srinivasan, MIT Touch Lab (2003); nextlevelbuilder/ui-ux-pro-max-skill quick reference §2

## Steps

### 1. Size every target

Minimum 44×44pt (iOS), 48×48dp (Android), 24×24 CSS px on web (larger for primary actions). When the visual icon is smaller, extend the hit area with padding.

### 2. Space targets apart

At least 8pt/dp between adjacent targets; avoid stacking small icons in rows.

### 3. Give feedback within ~100ms

Pressed state (highlight, ripple, opacity, subtle scale 0.95–0.98) that does not shift layout. Use haptics for confirmations and significant actions, sparingly.

### 4. Use standard gestures; never gesture-only

Tap, long-press, swipe, pinch as the platform defines them. Every gesture action also has a visible control (a swipe-to-delete row also has a delete in an edit mode or menu). Show affordances for swipe actions (partial reveal, chevron, hint).

### 5. Avoid gesture conflicts

One primary gesture per region; no horizontal swipe on main content that fights back-swipe; never block system gestures; add a movement threshold (~8–10pt) before a drag starts.

### 6. Respect safe areas and thumb reach

Keep primary controls inside safe-area insets and away from screen edges; place frequent actions in the lower, thumb-reachable zone on phones.

## Rules

- Targets ≥44pt / 48dp (≥24 CSS px web minimum).
- ≥8pt between targets.
- Visible press feedback without layout shift.
- Every gesture has a visible alternative; dragging has a single-tap alternative.
- Never override or block system gestures.
- Nothing interactive under the notch, status bar, or home indicator.

## Examples

**Message list:** Rows are 64pt tall with full-row tap area; swipe-left reveals Archive/Delete with a partial-reveal hint; long-press opens the same actions in a menu; delete triggers a light haptic and an Undo toast. Back-swipe from the left edge still works because row swipes start only after a 10pt horizontal threshold away from the edge.

## Common Mistakes

- **Icon-sized hit areas:** 20pt icons with no padding.
- **Hover-only actions** on touch devices.
- **Hidden gestures:** swipe actions with no hint or alternative.
- **Edge conflicts:** carousels that steal the back swipe.
- **Bottom bars under the home indicator.**

## When NOT to Use

- Desktop pointer-only tools — use `apply-fitts-law`.
- Accessibility conformance audits — use `apply-pointer-accessibility`.
- Choosing navigation structure — use `design-navigation-patterns`.
