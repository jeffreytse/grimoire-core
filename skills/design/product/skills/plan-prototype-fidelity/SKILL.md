---
name: plan-prototype-fidelity
description: Use when someone is about to build a prototype and nobody has said what question it must answer — a team jumps to a polished clickable mock for an early concept, user feedback fixates on colors instead of flow, or a paper sketch is being used to judge animation or performance.
source: Stephanie Houde and Charles Hill, "What Do Prototypes Prototype?" (Handbook of Human-Computer Interaction, 2nd ed., 1997); Jim Rudd, Ken Stern and Scott Isensee, "Low vs. High-Fidelity Prototyping Debate" (ACM interactions, 1996); Michael McCurdy et al., "Breaking the Fidelity Barrier" (CHI 2006); Carolyn Snyder, "Paper Prototyping" (2003); Bill Buxton, "Sketching User Experiences" (2007); owl-listener/designer-skills prototype-strategy (MIT)
tags: [prototyping, prototype-fidelity, paper-prototyping, design-validation, research-planning, risk-reduction]
related: [apply-throwaway-prototyping, apply-parallel-design, apply-realistic-prototype-content, run-usability-testing, run-design-sprint]
---

# Plan Prototype Fidelity

Start from the question the prototype must answer, decide which dimensions need to be real (role, look and feel, implementation; visual, content, interaction, breadth, depth), and build the cheapest prototype that answers it — no more finished than the decision requires.

## Why This Is Best Practice

**Adopted by:** Houde and Hill's role / look-and-feel / implementation model is a standard HCI framing for prototypes; paper prototyping (Snyder) and GV design sprints both pick fidelity to fit the question; McCurdy et al.'s mixed-fidelity dimensions are widely taught.
**Impact:** Over-fidelity wastes build time and invites feedback on polish ("I don't like that blue") while discouraging critique of structure; under-fidelity cannot answer questions about timing, data, or feel. Rudd et al. document that low-fidelity is better for exploring concepts and high-fidelity for validating details.
**Why best:** Fidelity is not one dial. Matching each dimension to the question gets valid answers fastest and keeps the prototype disposable.

Sources: Houde & Hill (1997); Rudd, Stern & Isensee (1996); McCurdy et al. (2006); Snyder (2003); Buxton (2007)

## Steps

### 1. Write the question and the decision

"Will first-time users understand the three-step setup without help?" → decision: keep or restructure the setup. If you can't name the decision, don't prototype yet.

### 2. Classify the question (Houde & Hill)

- **Role** — does this solve the user's problem, fit their context?
- **Look and feel** — what is it like to see, hear, touch?
- **Implementation** — can it be built, will it perform?
Integration prototypes cover all three; use them late.

### 3. Set each fidelity dimension

For the question, decide fidelity on: visual refinement, content realism, interactivity, breadth (how many features), and depth (how far each works). Content realism is often the one that matters most — fake text hides layout and comprehension problems.

### 4. Pick the method

- Sketches/paper — concept and flow, many alternatives, very early.
- Wireframe clickthrough — navigation and IA.
- Hi-fi static or clickable mock — visual hierarchy, brand, comprehension of real content.
- Coded prototype — motion, timing, real data, performance, accessibility with assistive tech.
- Wizard of Oz — behavior too expensive to build (AI, recommendations) faked by a human.

### 5. Time-box and declare it disposable

Fix the build budget up front. State the prototype will be thrown away so no one ships it.

### 6. Plan how you'll get the answer

Who sees it, what tasks, what counts as a pass. A prototype without a test plan answers nothing.

## Rules

- Question first, prototype second.
- Fidelity is set per dimension, not overall.
- Use real or realistic content whenever comprehension is in question.
- Lowest fidelity that answers the question.
- Prototypes are disposable by default.

## Examples

**Over-built:** A team spent two weeks on a polished prototype to learn whether users wanted a shared-calendar feature. Paper storyboards shown in interviews would have answered the role question in two days.

**Under-built:** A paper prototype couldn't show whether a drag-to-reorder list felt responsive; a small coded prototype with real data volume answered it.

## Common Mistakes

- **One-dial fidelity** — making everything high or everything low.
- **Lorem ipsum** in prototypes testing comprehension.
- **Polish bias** in feedback sessions.
- **Prototype becomes product** — throwaway code shipped.
- **Prototyping without a question.**

## When NOT to Use

- Engineering spikes to answer technical feasibility in code — use `apply-throwaway-prototyping`.
- The question is already answered by existing data or research.
