---
name: apply-doherty-threshold
description: Use when an interface feels sluggish even though nothing is technically broken — toggles, tab switches, filters, or autocomplete lag behind input, users double-click or lose their train of thought — or when a team needs per-interaction latency budgets instead of a single page-load target.
source: Doherty & Thadani, "The Economic Value of Rapid Response Time", IBM report GE20-0752 (1982); Jakob Nielsen, "Usability Engineering" (1993) ch. 5 — response time limits; Card, Moran & Newell, "The Psychology of Human-Computer Interaction" (1983); Google web.dev, "Interaction to Next Paint (INP)" and RAIL performance model; Jon Yablonski, "Laws of UX" (O'Reilly, 2nd ed. 2024); owl-listener/designer-skills doherty-threshold (MIT)
tags: [perceived-performance, response-time, latency-budget, interaction-design, user-flow, inp]
related: [design-loading-states, design-feedback-patterns, profile-web-vitals, apply-motion-design, design-component-state-matrix]
---

# Apply Doherty Threshold

Give every interaction class an explicit response-time budget — acknowledge input within about 100 ms and complete "immediate" interactions within about 400 ms — measure against it on real devices, and redesign the interaction (not just the spinner) where the budget cannot be met.

## Why This Is Best Practice

**Adopted by:** IBM's 1982 study by Walter Doherty and Ahrvind Thadani argued that productivity rises sharply when system response falls below roughly 400 ms, because users stay engaged instead of waiting. Nielsen's 0.1 s / 1 s / 10 s limits are the standard reference in HCI textbooks. Google's RAIL model and the Core Web Vitals metric Interaction to Next Paint (INP) operationalize the same idea for the web, treating an INP of 200 ms or less as "good".
**Impact:** Below roughly 100 ms, users perceive cause and effect as direct manipulation; past about a second, attention drifts and users start to doubt the action registered, leading to repeat clicks, abandoned flows, and errors.
**Why best:** A single page-load target hides the latency users feel most — the hundreds of small interactions after load. Per-interaction budgets make slowness visible to design and engineering early, and push teams toward structural fixes (local state, prefetching, optimistic updates) rather than decorating waits.

Sources: Doherty & Thadani (IBM, 1982); Nielsen, *Usability Engineering* (1993); Card, Moran & Newell (1983); web.dev INP and RAIL documentation; Yablonski, *Laws of UX* (2024)

## Steps

### 1. Inventory interactions by expectation

List the interactions on the screen or flow and classify each:

| Class | Examples | Budget |
|---|---|---|
| Direct manipulation | press state, drag, typing echo, toggle | visual response ≤ 100 ms |
| Immediate | tab switch, filter, expand, autocomplete, in-app navigation | complete ≤ ~400 ms |
| Short task | save, search across server, submit form | acknowledge ≤ 100 ms, finish ≤ ~1 s or show progress |
| Long task | export, upload, report generation | progress + ability to leave |

### 2. Measure where users are, not where developers are

Profile on mid-range devices and throttled networks. Use field data (INP, interaction timings in RUM) for the real distribution; look at the 75th percentile, not the median.

### 3. Separate acknowledgement from completion

Every input gets an immediate visual change on the element touched (pressed state, checkbox fills, optimistic row insert) even when the work behind it takes longer. Acknowledgement is a design requirement; completion is an engineering budget.

### 4. Redesign interactions that miss the budget

Prefer structural fixes over indicators:
- Keep data needed for immediate interactions local (prefetch next tab, cache filter options).
- Apply optimistic updates for low-risk, reversible actions; reconcile and surface failures clearly.
- Debounce expensive work behind typing, but echo keystrokes instantly.
- Break long main-thread tasks so input is never blocked.
Only after these, choose a loading treatment (see `design-loading-states`).

### 5. Avoid manufacturing waits

Do not add spinners for actions that finish under ~400 ms (the flash reads as jank), and keep decorative transitions short enough that they never block the next input.

### 6. Write the budget into the spec

Record budgets per interaction in the design spec and the definition of done, and add regression checks (performance tests or RUM alerts) so budgets survive later releases.

## Rules

- Acknowledge every input visually within ~100 ms.
- Treat ~400 ms as the ceiling for anything users expect to be immediate.
- Budget the 75th percentile on realistic devices, not the developer laptop.
- Fix the interaction before decorating the wait.
- Never let animation sit between the user and their next action.

## Examples

**Filter panel:** Applying a filter re-queried the server (900 ms p75). The team prefetched the result set for the visible facets and filtered client-side; filter application dropped well under 400 ms and the spinner was removed.

**Like button:** Server round-trip took ~600 ms, and users tapped twice. Optimistic toggle with instant pressed state; on failure the button reverts with an inline "Couldn't save" message.

## Common Mistakes

- **Quoting 400 ms as a hard scientific law** — it is a design target from productivity observations, not a cliff.
- **Optimizing load time only** while post-load interactions stay slow.
- **Optimistic UI for destructive or financial actions**, where a later failure misleads the user.
- **Spinner flash** on sub-second actions.
- **Measuring on high-end hardware** and declaring victory.

## When NOT to Use

- Choosing which loading indicator to show for an unavoidable wait — use `design-loading-states`.
- Diagnosing page-load metrics such as LCP or CLS — use `profile-web-vitals`.
- Deliberate pacing where a pause builds trust (e.g. a brief "checking" step in a security flow) — keep it intentional and short.
