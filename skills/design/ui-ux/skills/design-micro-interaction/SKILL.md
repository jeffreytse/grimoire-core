---
name: design-micro-interaction
description: Use when a single-purpose interaction — a toggle, like button, pull-to-refresh, password reveal, swipe-to-archive, autosave indicator, or setting change — is handed to engineering as a static mockup and the details (what triggers it, edge cases, feedback, what happens on repeat or failure) get invented during build or differ across platforms.
source: Dan Saffer, "Microinteractions — Designing with Details" (O'Reilly, 2013) — trigger, rules, feedback, loops and modes; Jakob Nielsen, "10 Usability Heuristics" (1994) — visibility of system status; Apple Human Interface Guidelines, "Feedback" and "Playing haptics"; W3C, WCAG 2.2 SC 2.3.3 Animation from Interactions and SC 4.1.3 Status Messages; owl-listener/designer-skills micro-interaction-spec (MIT)
tags: [microinteractions, interaction-spec, feedback, design-handoff, ui-details, motion]
related: [apply-motion-design, design-component-state-matrix, design-feedback-patterns, apply-easing-and-timing, apply-reduced-motion]
---

# Design Micro-Interaction

Specify each micro-interaction completely using Saffer's four parts — trigger, rules, feedback, and loops/modes — including failure, repeat, and accessibility behavior, so it is built the same way everywhere and feels deliberate.

## Why This Is Best Practice

**Adopted by:** Dan Saffer's *Microinteractions* (2013) introduced the trigger–rules–feedback–loops/modes model, now standard in interaction-design curricula and design-system specs. Platform guidelines (Apple HIG feedback and haptics, Material motion) and Nielsen's "visibility of system status" heuristic set the expectation that every action yields immediate, proportional feedback. WCAG 2.2 requires non-essential motion triggered by interaction to be disableable and status changes to be announced to assistive technology.
**Impact:** Micro-interactions are where products feel polished or broken: an unclear toggle state, a like that silently fails, a swipe with no threshold feedback. Unspecified details are filled in differently by each engineer and platform.
**Why best:** A four-part spec forces decisions about edge cases (offline, double-tap, failure) that mockups cannot show, and makes the interaction testable.

Sources: Saffer, *Microinteractions* (2013); Nielsen heuristics (1994); Apple HIG; WCAG 2.2 SC 2.3.3 and 4.1.3

## Steps

### 1. State the single purpose

One sentence: what the user accomplishes ("Mark a message as important"). If it has two purposes, split it into two micro-interactions.

### 2. Define the trigger

- **User-initiated:** control, gesture, or keyboard shortcut; make the trigger look actionable and show its current state.
- **System-initiated:** the condition that fires it (sync complete, threshold reached).
- Include keyboard and assistive-technology equivalents for every gesture.

### 3. Write the rules

Describe what happens step by step, including constraints and edge cases: what can't happen (disabled conditions), double activation, offline behavior, server failure, and undo. Prefer smart defaults; don't ask the user what the system can know.

### 4. Specify feedback

For each rule outcome, define visual change, motion (duration, easing), sound, and haptics as applicable. Acknowledge within about 100 ms. Feedback is proportional — small actions get small feedback. Announce state changes via accessible status messages where they aren't conveyed by focus.

### 5. Define loops and modes

- **Loops:** what changes on repeat or over time (a hint shown only on first use, a timer, a retry backoff).
- **Modes:** avoid them; if unavoidable (edit mode), make the mode visually obvious and easy to exit.

### 6. Document as a spec table

| Part | Content |
|---|---|
| Purpose | … |
| Trigger | control, gesture, keyboard, AT equivalent |
| Rules | sequence, constraints, edge cases, failure, undo |
| Feedback | visual, motion (ms, easing), audio, haptic, AT announcement |
| Loops/modes | first-use, repeat, long-term behavior |
| Reduced motion | alternative feedback |

### 7. Prototype and verify on devices

Build an interactive prototype at real timing, check it on target devices, and confirm failure and reduced-motion paths.

## Rules

- One micro-interaction, one purpose.
- Every user trigger has a keyboard and assistive-technology equivalent.
- Every rule outcome — including failure — has defined feedback.
- Motion is non-essential and respects reduced-motion settings.
- Avoid modes; if used, make them obvious and escapable.

## Examples

**Favorite button:** Spec covered tap and keyboard trigger; optimistic fill with a 150 ms scale pulse; on server failure revert with an inline message; double-tap ignored while a request is pending; `aria-pressed` toggled; reduced motion replaces the pulse with a color change only.

**Swipe to archive:** Spec defined the threshold distance, color and icon reveal before the threshold, haptic tick at the threshold, undo snackbar for 5 seconds, and an "Archive" action in the overflow menu as the non-gesture equivalent.

## Common Mistakes

- **Specifying only the happy path** — failure and offline behavior get improvised.
- **Gesture-only triggers** with no visible or keyboard equivalent.
- **Over-celebration** — big animations on routine actions that slow repeat use.
- **Unannounced state changes** for screen-reader users.
- **Hidden modes** that trap users.

## When NOT to Use

- Defining a product-wide motion language — use `apply-motion-design` or `design-animation-system`.
- Listing all visual states of a component — use `design-component-state-matrix`.
- System-level confirmations and notifications across flows — use `design-feedback-patterns`.
