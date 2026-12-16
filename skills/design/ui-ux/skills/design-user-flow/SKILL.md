---
name: design-user-flow
description: Use when specifying how users move through a feature — signup, checkout, invite, settings change — and the design jumps straight to screens, so branches, decision points, error and recovery paths, system events, and exits are missing until engineering or QA finds them.
source: Jesse James Garrett, "A Visual Vocabulary for Describing Information Architecture and Interaction Design" (2002); Nielsen Norman Group, "Wireflows" (Laubheimer, 2016) and "User Journeys vs. User Flows"; Dan Brown, "Communicating Design" (2nd ed., 2010); ISO 5807 flowchart symbols; owl-listener/designer-skills user-flow-diagram (MIT)
tags: [user-flows, task-flows, wireflows, interaction-design, error-paths, information-architecture]
related: [design-user-journey-map, design-information-architecture, write-design-spec, write-annotated-wireframe, apply-error-prevention, design-onboarding-flow]
---

# Design User Flow

For each user goal, diagram the path from entry to completion: screens, user actions, decisions with their criteria, system processes, error and recovery paths, and exits — happy path first, then branches — with consistent notation and a label on every arrow.

## Why This Is Best Practice

**Adopted by:** Garrett's visual vocabulary standardized flow notation for interaction design; UX teams use task flows, user flows, and wireflows (NN/g) to agree on behavior before screens; flowchart symbols follow long-standing conventions (ISO 5807).
**Impact:** Screens designed in isolation miss states between them — what happens on invalid input, expired links, lost permissions, or back navigation. Mapping the flow first exposes these branches early, sizes the work, and gives engineering and QA a shared map of paths to build and test.
**Why best:** The alternatives — designing screens and inferring flow, or prose descriptions — hide branches and error paths. A diagram per goal makes every path explicit and reviewable.

Sources: Garrett (2002); NN/g wireflows and journeys vs flows; Brown (2010); ISO 5807; owl-listener/designer-skills (MIT)

## Steps

### 1. Define the goal and user

One flow per goal and user type ("invited teammate joins a workspace").

### 2. Mark entry points

Every way in: email link, direct URL, in-app button, deep link; note the state the user arrives in (signed in or not).

### 3. Map the happy path

Screens (rectangles), user actions (labels on arrows), end point.

### 4. Add decisions and branches

Diamonds with explicit criteria ("Has account?", "Link expired?"); one outcome per arrow.

### 5. Add errors, recovery, and exits

Validation errors, network failures, permission denials, cancel and back, timeouts — and where each returns the user. Prevent errors where possible (`apply-error-prevention`).

### 6. Show system processes and events

Background actions, emails, notifications, async waits.

### 7. Choose the format

Task flow (single path), user flow (branches by user or choice), or wireflow (flow with screen thumbnails) for UI-heavy reviews. Split diagrams that exceed one readable page.

### 8. Review and link

Walk through with engineering and QA; link screens to the spec (`write-design-spec`).

## Rules

- One flow per goal.
- Happy path first, then every branch.
- Every arrow labeled with its trigger.
- Error and recovery paths are required.
- Consistent notation.

## Examples

**Workspace invite:** Flow revealed 4 entry states (new user, existing user signed out, signed in to another workspace, expired invite) and 2 missing screens (expired-link recovery, account-switch confirmation). Added before visual design; QA used the diagram's 9 paths as test cases.

## Common Mistakes

- **Happy path only.**
- **Unlabeled arrows.**
- **Many goals in one diagram.**
- **Ignoring entry states** (signed out, deep link).
- **Mixing emotional journey with flow logic.**

## When NOT to Use

- Emotional, cross-channel experience over time — use `design-user-journey-map`.
- Site structure and navigation — use `design-information-architecture`.
