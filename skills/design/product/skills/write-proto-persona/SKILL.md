---
name: write-proto-persona
description: Use when a team needs a shared picture of its target user to start designing or prioritizing, but has little or no research yet — and wants to write down its current assumptions about that user explicitly so they can be tested, instead of each person designing for a different imagined customer.
source: Jeff Gothelf & Josh Seiden, "Lean UX" (3rd ed., O'Reilly, 2021) — proto-personas; Alan Cooper, "The Inmates Are Running the Asylum" (1999) — personas; Indi Young, "Practical Empathy" (2015) — behavior over demographics; Tamara Adlin & John Pruitt, "The Essential Persona Lifecycle" (2010) — assumption personas; deanpeters/Product-Manager-Skills proto-persona (CC BY-NC-SA 4.0)
tags: [proto-persona, lean-ux, assumption-persona, product-team, user-modeling, hypothesis-driven-design]
related: [design-user-persona, apply-lean-ux-canvas, run-user-interview, apply-jobs-to-be-done, write-concept-storyboard]
---

# Write a Proto-Persona

Capture the team's best current guess about a target user — behaviors, context, pains, and goals — in a one-page, explicitly labeled hypothesis that is validated and revised as research comes in.

## Why This Is Best Practice

**Adopted by:** Proto-personas are a core Lean UX technique (Gothelf & Seiden) and appear as "assumption personas" in Adlin & Pruitt's persona lifecycle; product and UX teams use them to align quickly before or alongside research.
**Impact:** Making assumptions visible exposes disagreement inside the team at the start, and turns an implicit "user" into specific hypotheses that interviews can confirm or kill.
**Why best:** Waiting for fully validated personas stalls early work; skipping personas leaves everyone designing for themselves. A proto-persona is fast, explicit about its uncertainty, and designed to be replaced by evidence.

Sources: Gothelf & Seiden, *Lean UX* (2021); Cooper (1999); Adlin & Pruitt (2010); Young, *Practical Empathy* (2015)

## Steps

### 1. Gather what you already know

Pull existing signals: support tickets, sales notes, analytics segments, reviews, team members' customer contact. Note which statements come from evidence and which from opinion.

### 2. Name the persona by role and situation

Use a memorable name plus a descriptor ("Ops-lead Olivia, runs a 12-person field crew"). One or two proto-personas, not ten — each must represent a genuinely different behavior pattern.

### 3. Describe behavior and context, not just demographics

Fill a four-quadrant sheet:

| Quadrant | Contents |
|----------|----------|
| **Profile** | Role, environment, tools used today, constraints (time, budget, authority) |
| **Behaviors** | What they do now to get the job done, how often, with whom |
| **Pains** | What goes wrong, what it costs them, current workarounds |
| **Goals** | The outcomes they want; how they judge success |

Demographics belong only if they change behavior.

### 4. Add a voice

Write one or two representative quotes — from real customers if available, marked "paraphrased" or "imagined" otherwise.

### 5. Mark confidence on every line

Tag each statement as **evidence** (cite the source) or **assumption**. Highlight the assumptions that, if wrong, would most change the product.

### 6. Turn top assumptions into research questions

For each high-impact assumption write what you need to learn and how ("Do field leads approve timesheets on mobile? — observe three crews"). Hand these to `run-user-interview`.

### 7. Revise and graduate

Update after each round of research. When most lines rest on evidence from multiple participants, graduate it to a validated persona (`design-user-persona`) and retire the proto version.

## Rules

- Label it "proto" and keep assumption tags visible.
- Behaviors and goals over demographics.
- At most two or three proto-personas per initiative.
- Every key assumption has a research question attached.
- Revise after research; never freeze a proto-persona.

## Examples

**New scheduling feature:** The team writes "Clinic manager Carla." Pains include double-booking caused by phone and online bookings (evidence — support tickets) and a belief she manages schedules on a desktop (assumption). Three clinic visits show she uses a shared tablet at reception, changing the primary platform.

**B2B analytics product:** Two proto-personas — a data analyst and a department head — expose a team disagreement about who buys. Interviews confirm the head buys but the analyst gatekeeps, shaping both onboarding and pricing.

## Common Mistakes

- **Demographics without behavior** ("35, lives in a city, likes coffee").
- **Treating the proto-persona as fact** in roadmaps and pitches.
- **Too many personas**, diluting focus.
- **The ideal customer** the team wishes existed, not the likely one.
- **Never revisiting** after research.

## When NOT to Use

- Research data already exists — build a validated persona with `design-user-persona`.
- The user is well known and the question is a specific usability issue — run `run-usability-testing`.
- Market sizing or segmentation for go-to-market — use segmentation methods instead.
