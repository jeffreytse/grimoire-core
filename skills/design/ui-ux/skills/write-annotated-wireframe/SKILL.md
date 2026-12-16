---
name: write-annotated-wireframe
description: Use when defining a page or screen's structure before visual design and the wireframe is just grey boxes — so content priority, required versus optional content, dynamic data sources, interactions, responsive changes, and states are left implicit and get decided ad hoc later.
source: Dan Brown, "Communicating Design" (2nd ed., 2010) — wireframes and annotations; Jesse James Garrett, "The Elements of User Experience" (2nd ed., 2010) — skeleton plane; Nielsen Norman Group, wireframing and content-first guidance; W3C WAI page-structure tutorial (headings and regions); owl-listener/designer-skills wireframe-spec (MIT)
tags: [wireframes, annotations, content-priority, information-architecture, responsive-design, ux-documentation]
related: [design-user-flow, write-design-spec, design-information-architecture, plan-prototype-fidelity, apply-realistic-prototype-content, design-visual-hierarchy]
---

# Write Annotated Wireframe

Lay out a screen's structure in greyscale, number content blocks by priority, and annotate each block with its content rules, source, interactions, states, responsive behavior, and accessibility structure — so stakeholders agree on what the page does before anyone debates how it looks.

## Why This Is Best Practice

**Adopted by:** Wireframes are the skeleton-plane deliverable in Garrett's model and a staple of UX documentation (Brown); annotated wireframes are standard handoff between UX, content, and engineering in agencies and product teams. Content-first practice puts priority and real content requirements ahead of styling.
**Impact:** Unannotated wireframes communicate layout but not behavior or content rules, so questions resurface at visual design or build. Numbered priority and explicit annotations align stakeholders early, when changes are cheapest, and keep reviews about structure rather than color.
**Why best:** The alternatives — jumping to high-fidelity mockups, or wireframes without notes — invite aesthetic debate and leave behavior undecided. Greyscale plus annotation isolates structure and makes decisions explicit.

Sources: Brown (2010); Garrett (2010); NN/g wireframing guidance; W3C WAI page structure; owl-listener/designer-skills (MIT)

## Steps

### 1. Start from goal and content inventory

Page purpose, primary action, and the content and data it must show.

### 2. Rank content blocks

Number blocks by priority (1 = most important); priority drives placement on small screens.

### 3. Lay out in greyscale

Boxes, real labels for navigation and buttons, image placeholders with aspect ratios; no color or brand styling. Fidelity per need (`plan-prototype-fidelity`).

### 4. Annotate each block

| Annotation | Example |
|------------|---------|
| Content | Heading level, length limits, required vs optional |
| Source | Static, CMS, API, personalized |
| Interaction | What click, hover, or submit does |
| States | Empty, loading, populated, error |
| Responsive | Reorders, collapses, or hides at breakpoints |
| Accessibility | Heading hierarchy, landmarks, focus order |

### 5. Show key states and breakpoints

At minimum: populated and empty, desktop and mobile.

### 6. Review structure, then hand forward

Review with content, engineering, and stakeholders; feed decisions into the flow (`design-user-flow`) and later the spec (`write-design-spec`).

## Rules

- Greyscale; structure over styling.
- Number blocks by priority.
- Annotate behavior, content, and states, not only layout.
- Real labels for navigation and actions.
- Include mobile and empty states.

## Examples

**Account dashboard:** Seven numbered blocks; annotations mark "Usage this month" as API-driven with a loading skeleton and an empty state for new accounts, "Announcements" as CMS and optional (hidden when empty), and mobile order 1-3-2-4. Review cut two low-priority blocks before visual design started.

## Common Mistakes

- **Unannotated boxes.**
- **Color and brand styling** pulling reviews off structure.
- **Lorem ipsum labels** for navigation and buttons.
- **Only the populated desktop state.**

## When NOT to Use

- Visual design exploration.
- Grid mechanics — use `design-grid-system`.
- Developer handoff of final designs — use `write-design-spec`.
