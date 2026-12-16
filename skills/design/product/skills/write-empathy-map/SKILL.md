---
name: write-empathy-map
description: Use when a team has fresh interview, observation, or support data about one user type and needs a fast, shared picture of what that user says, thinks, does, and feels — before ideation, when onboarding people to a project, or when discussions keep projecting the team's own assumptions onto users.
source: Dave Gray, "Gamestorming" (with Brown & Macanufo, O'Reilly 2010) and "Updated Empathy Map Canvas" (XPLANE, 2017); Nielsen Norman Group, "Empathy Mapping — The First Step in Design Thinking" (Gibbons, 2018); Jeff Gothelf & Josh Seiden, "Lean UX" (2013); owl-listener/designer-skills empathy-map (MIT)
tags: [empathy-map, user-research-synthesis, design-thinking, team-alignment, designer, user-understanding]
related: [write-research-synthesis, design-user-persona, apply-design-thinking, apply-jobs-to-be-done, run-user-interview]
---

# Write Empathy Map

Synthesize research about one user type into Says / Thinks / Does / Feels quadrants plus pains and gains, with every entry traceable to evidence, and turn the contradictions into design questions.

## Why This Is Best Practice

**Adopted by:** Created by Dave Gray at XPLANE, popularized through *Gamestorming*, and taught as a standard design-thinking synthesis tool by NN/g and IDEO-style programs.
**Impact:** A one-page map built in under an hour aligns a team on who it is designing for and exposes gaps in what it actually knows.
**Why best:** Personas take longer and often decay into fiction; raw notes are too long to share. The empathy map is quick, collaborative, and — crucially — its quadrant split separates observed behavior from inferred thoughts, revealing say/do gaps.

Sources: Gray et al., *Gamestorming* (2010); Gray, updated canvas (2017); NN/g (2018); Gothelf & Seiden, *Lean UX* (2013)

## Steps

### 1. Pick one user and one context

One map per user type, ideally per situation ("first-time account admin setting up billing"). Mixing segments averages away the insight.

### 2. Gather the evidence

Interview notes and transcripts, observation notes, support tickets, survey verbatims. If there is no research, label the map "assumption map" and treat every entry as a hypothesis.

### 3. Fill the quadrants

- **Says** — verbatim quotes (in quotation marks, with participant ID)
- **Does** — observed actions, workarounds, tools used
- **Thinks** — beliefs and concerns inferred from what they said and did (mark as inference)
- **Feels** — emotional states and their triggers ("anxious when the total changes at the last step")

The updated canvas adds **Sees** and **Hears** (environment and influences) and a **Goal** at the top: what they need to do and how they will know they succeeded.

### 4. Add pains and gains

Pains: frustrations, fears, obstacles. Gains: what success, relief, or progress looks like to them.

### 5. Find the tensions

Compare Says against Does, and Thinks against Feels. Contradictions ("says security is critical; reuses one password everywhere") are where the design opportunity usually is.

### 6. Turn tensions into insights and questions

Write 3–5 insight statements and "How might we" questions. List what you still don't know as the next research question.

## Rules

- One user type per map.
- Every Says entry is a real quote; every Thinks/Feels entry is marked as inference.
- Label assumption-only maps as such.
- Build it collaboratively, from evidence on the wall.
- End with insights and open questions, not just filled boxes.

## Examples

**Payroll admin:** Says "I double-check everything" (P3, P7); Does exports to a spreadsheet to verify totals before every run; Feels exposed because errors land on colleagues' pay. Insight: trust in totals, not speed, is the blocker — HMW let admins verify a run without leaving the product?

**Assumption map flagged:** A team's first map for a new market had no Says entries — the gap itself justified five interviews before ideation.

## Common Mistakes

- **Inventing content** without research, then treating it as fact.
- **Merging several segments** into one blurred map.
- **Putting inferences in Says** — losing the evidence trail.
- **Stopping at the canvas** — no insights or questions extracted.
- **Treating it as a persona** that lives for years.

## When NOT to Use

- You need a durable archetype used across many decisions — use `design-user-persona`.
- You need the experience across time and touchpoints — use `design-user-journey-map`.
- You need full synthesis across many studies — use `write-research-synthesis`.
