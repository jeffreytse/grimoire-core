---
name: apply-throwaway-prototyping
description: Use when facing a design question you can't answer by thinking — does this state model or logic feel right, what should this UI look like, which of several architectures fits — and the team is about to commit to production code, or debate in circles, before anyone has tried it.
source: Frederick Brooks, "The Mythical Man-Month" (1975) — "plan to throw one away"; Bill Buxton, "Sketching User Experiences" (2007); Kent Beck, "Extreme Programming Explained" (1999) — spike solutions; Matt Pocock skills (prototype) and pstack (principle-exhaust-the-design-space), MIT
tags: [prototyping, spike, design-exploration, throwaway-code, ui-variants, decision-making]
related: [apply-design-thinking, plan-vertical-slice-tasks, write-adr, run-usability-testing, apply-first-principles]
---

# Apply Throwaway Prototyping

Answer a design question by building a quick, disposable prototype — or two or three competing ones — that is trivial to run, surfaces its state, and is discarded once the decision is made.

## Why This Is Best Practice

**Adopted by:** Brooks's advice to "plan to throw one away," XP's spike solutions (Beck), and design practice of sketching multiple alternatives (Buxton; IDEO's prototyping culture) are standard in software and product design. Agent-workflow collections (Matt Pocock's prototype skill, pstack's "exhaust the design space") apply it to AI-assisted development, where prototypes are cheap to generate.
**Impact:** Dow et al.'s experiments on parallel prototyping (ACM TOCHI, 2010) found that designers who created multiple prototypes in parallel produced better-rated results than those iterating on a single design, because comparing alternatives prevents early fixation. Spikes resolve uncertainty in hours instead of weeks of production work on a wrong assumption.
**Why best:** The alternatives — debating designs abstractly, or building the first idea as production code — either stall or lock in a design before it's tested. A throwaway prototype makes the question concrete, and its disposability keeps it cheap and honest.

Sources: Brooks, "The Mythical Man-Month" (1975), ch. 11; Buxton, "Sketching User Experiences" (2007); Beck, "Extreme Programming Explained" (1999); Dow et al., "Parallel Prototyping Leads to Better Design Results," ACM TOCHI 17(4) (2010); mattpocock/skills `prototype`; backnotprop/pstack `principle-exhaust-the-design-space`

## Steps

### 1. Write the question

One question the prototype must answer: "Does this state machine handle cancellation cleanly?" or "Which of three layouts makes the comparison clearest?" No question, no prototype.

### 2. Choose single or competing prototypes

For novel UI interactions or architectural decisions with no precedent, build 2–3 competing variants and compare side by side. For a specific logic check, one is enough.

### 3. Build it disposable

- Mark it clearly as throwaway; place it near where the real code will live.
- Make it trivial to run (one command).
- Keep state in memory; no persistence unless that's the question.
- Skip polish: no tests, abstractions or error handling beyond what's needed to run.

### 4. Surface the state

After each action or variant switch, print or render the full relevant state so the decision-maker sees exactly what changed.

### 5. Decide

Try the prototype with the people who decide (and users, for UI). Record the decision and why (`write-adr` for significant ones).

### 6. Discard and capture

Fold the validated decision into real code written properly (`plan-vertical-slice-tasks`). Don't promote prototype code to production. Keep a reference (branch, commit or notes) as evidence for the decision.

## Rules

- Every prototype answers a stated question.
- Build competing variants for novel decisions.
- Disposable by design: no polish, no persistence by default.
- Make state visible.
- Decide, record, then discard.
- Never ship prototype code as production.

## Examples

**Choosing an undo model for an editor:** Question: command-pattern undo vs snapshot undo — which handles collaborative edits better? Two 150-line prototypes in a scratch folder, each runnable with one command, printing document state after every operation. Running the same edit sequence shows snapshot undo discarding a collaborator's change. Decision recorded in an ADR; production code uses commands.

## Common Mistakes

- **No question:** prototypes that wander into half-built features.
- **Prototype becomes production:** shortcuts shipped to users.
- **Polishing the prototype:** time spent on what will be thrown away.
- **Only one variant for a novel decision:** early fixation.
- **Hidden state:** reviewers can't see what the prototype shows.

## When NOT to Use

- Decisions already settled by precedent in the codebase — follow the pattern.
- Questions answerable by reading docs or data.
- Incremental changes to well-understood features — build them properly.
