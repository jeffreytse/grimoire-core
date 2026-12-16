---
name: apply-concept-selection-matrix
description: Use when a team must converge on one design direction from several competing concepts and the discussion is circling on taste, seniority, or who argues loudest — or when a past decision keeps getting relitigated because nobody recorded why the alternatives lost.
source: Stuart Pugh, "Total Design — Integrated Methods for Successful Product Engineering" (1991) — concept selection matrix; Karl T. Ulrich and Steven D. Eppinger, "Product Design and Development" (7th ed., 2020) — concept screening and scoring; Daniel Kahneman, Olivier Sibony and Cass Sunstein, "Noise" (2021) — structuring judgments; owl-listener/designer-skills concept-selection (MIT)
tags: [concept-selection, pugh-matrix, decision-making, design-review, convergence, criteria-weighting]
related: [apply-parallel-design, apply-prioritization-framework, plan-prototype-fidelity, run-usability-testing, apply-premortem]
---

# Apply Concept Selection Matrix

Fix decision criteria before comparing concepts, score every concept (including the current design) against a reference, select one, and record what each rejected concept was testing and what would bring it back.

## Why This Is Best Practice

**Adopted by:** Pugh's concept selection matrix and Ulrich & Eppinger's two-stage screening/scoring are standard methods in product development and engineering design courses and practice; structured, criteria-first decision protocols are recommended in Kahneman et al.'s work on reducing judgment noise.
**Impact:** Criteria written after seeing the options tend to describe the option already preferred. Fixing them first, and scoring each criterion separately, reduces anchoring and halo effects and makes the decision auditable.
**Why best:** The alternative — open discussion ending in a vote or the senior person's call — is fast but unrepeatable. A matrix surfaces where concepts genuinely differ, exposes priority conflicts, and leaves a record that prevents relitigating.

Sources: Pugh (1991); Ulrich & Eppinger (2020); Kahneman, Sibony & Sunstein (2021)

## Steps

### 1. Name the decider and the deadline

A selection with no owner defaults to the loudest voice.

### 2. Write criteria before looking at the set

Derive them from the brief's success criteria, user research, and principles. Each must be able to fail a concept: "completes the core task in three steps or fewer," not "better UX." Mark each as a **threshold** (fail = out) or a **trade-off** (weighed).

### 3. Screen with thresholds

Drop concepts that fail any threshold — accessibility requirements, technical constraints, legal needs. Include the incumbent design; it doesn't get a pass for existing.

### 4. Score relative to a reference (Pugh)

Pick one concept (often the incumbent) as the datum. For each trade-off criterion, rate the others +, 0, or − relative to it. Optionally move to weighted 1–5 scoring once the set narrows (Ulrich & Eppinger). Score one criterion across all concepts at a time, not one concept across all criteria — this limits halo effects.

### 5. Use evidence where it exists

A test result, a constraint, or data beats opinion. Note which scores are evidence-backed and which are judgment.

### 6. Look for improvement, then select

Ask whether a weakness in a strong concept can be fixed by borrowing a specific element from another — Pugh's matrix is meant to iterate. Then choose. Do not graft a feature from every concept into an unargued hybrid.

### 7. Record the decision

For the winner: why, and what it sacrifices. For each loser: what it was testing, what it lost on, and what evidence would revive it. Keep rejected concepts retrievable.

## Rules

- Criteria before comparison.
- Thresholds and trade-offs are never mixed silently.
- Score criterion by criterion across concepts.
- The incumbent is scored like any other concept.
- Every decision states its cost.

## Examples

**Split result:** Concept A wins on speed, B on error prevention, and they tie elsewhere. The matrix shows the team never ranked speed versus safety — a priority question escalated to the product lead, who picks safety for a payments flow. B wins with the cost recorded.

**Revival note:** "Concept C (conversational setup) lost on discoverability for expert users. Revisit if onboarding completion stays below target after launch."

## Common Mistakes

- **Writing criteria after scoring** to justify a favorite.
- **Unfalsifiable criteria** like "feels modern."
- **Mismatched fidelity** so polish decides.
- **Summing weighted scores as if precise** — small differences are noise.
- **Not recording losers**, so the debate returns next quarter.

## When NOT to Use

- The change can be measured with live traffic — use `design-experiment`.
- You haven't generated real alternatives yet — use `apply-parallel-design`.
- Choosing which problem or roadmap item to pursue — use `apply-prioritization-framework`.
