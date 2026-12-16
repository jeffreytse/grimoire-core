---
name: apply-parallel-design
description: Use when a team is about to refine the first design idea that came up — one mockup is on the table, critique feels like a verdict on its author, alternatives were never seriously explored, or a high-stakes flow is being designed — and you want several genuinely different concepts before committing.
source: Steven P. Dow, Alana Glassco, Jonathan Kass, Melissa Schwarz, Daniel L. Schwartz and Scott R. Klemmer, "Parallel Prototyping Leads to Better Design Results, More Divergence, and Increased Self-Efficacy" (ACM TOCHI, 2010); Jakob Nielsen and Jan Maurits Faber, "Improving System Usability Through Parallel Design" (IEEE Computer, 1996); Bill Buxton, "Sketching User Experiences" (2007); owl-listener/designer-skills parallel-concepts (MIT)
tags: [parallel-prototyping, divergent-thinking, concept-exploration, design-critique, ideation, fixation-avoidance]
related: [apply-concept-selection-matrix, plan-prototype-fidelity, apply-design-thinking, run-design-sprint, apply-throwaway-prototyping]
---

# Apply Parallel Design

Create several meaningfully different solutions to the same problem at comparable effort and fidelity, review them side by side, and only then converge — so the decision is made among real alternatives rather than by refining whatever came first.

## Why This Is Best Practice

**Adopted by:** Parallel design is a standard step in IDEO-style design thinking, Google Ventures design sprints ("sketch" day produces many independent solutions), and Nielsen's usability engineering lifecycle. Buxton argues that design is choosing among alternatives, so sketching many is the core of the craft.
**Impact:** Dow et al. found that designers who created and got feedback on multiple prototypes in parallel produced better-rated final designs, more diverse ideas, and higher self-efficacy than those who iterated serially for the same total time. Nielsen and Faber found that merging the best ideas from independent parallel designs improved usability beyond any single version.
**Why best:** Serial iteration optimizes a local design and anchors everyone on the first idea (design fixation). Parallel exploration improves the team's model of the solution space and makes critique about options, not people.

Sources: Dow et al. (2010); Nielsen & Faber (1996); Buxton (2007)

## Steps

### 1. State the question the set must answer

"Should bulk editing be inline, modal, or a dedicated workspace?" A set without a question is a portfolio, not an exploration.

### 2. Pick the dimension of difference

Concepts must differ in what the user *does*, not how it looks: sequence of steps, unit of interaction (one item vs batch), division of labor (user decides vs system decides), entry point, commitment point (where the action becomes irreversible).

### 3. Generate independently

Have designers (or one designer in separate time boxes) sketch alone before sharing, to avoid converging early. Sketch-level fidelity keeps the cost of each concept low.

### 4. Size the set by cost and stakes

Typically three to five. Three cheap sketches beat two polished mockups. Drop any concept whose purpose you can't state.

### 5. Hold fidelity and effort equal

Same visual language, same level of finish, each concept defensible. A deliberately weak strawman corrupts the comparison.

### 6. Review side by side

Critique and, where possible, put concepts in front of users together; ask what each does well, not which is "best."

### 7. Converge deliberately

Use `apply-concept-selection-matrix` to pick or recombine with stated criteria, and record what each rejected concept was exploring.

## Rules

- Generate alone, then share.
- Differences must be behavioral, not cosmetic.
- Comparable fidelity across the set.
- No strawmen — every concept must be one you would build.
- Spread early, while a concept costs a sketch, not a build.

## Examples

**Behavioral variety:** For invoice approval, three concepts: (1) a queue reviewed one at a time, (2) a table with bulk approve, (3) auto-approval under a threshold with exceptions only. They test different divisions of labor — useful. A fourth that was concept 2 in a card layout was cut.

**Fixation avoided:** A PM's whiteboard sketch was the de facto design. Running three parallel concepts revealed users preferred the exception-only model, which nobody had drawn.

## Common Mistakes

- **Color-and-layout variants** presented as different concepts.
- **Unequal fidelity**, so the polished one wins on finish.
- **Group brainstorming first**, which converges ideas before anyone works alone.
- **Too many concepts too late**, when each costs a build.
- **Merging every concept's features** into an incoherent hybrid.

## When NOT to Use

- The solution is constrained by an established platform convention — follow it.
- A tiny, reversible change better settled by shipping and measuring — use `design-experiment`.
- You haven't agreed which problem to solve — frame the problem first.
