---
name: run-design-critique
description: Use when a team reviews in-progress design work and sessions drift into personal taste, design-by-committee, or silent approval; when designers leave a review unsure what to change; or when feedback arrives too late (polish stage) to affect the direction.
source: Adam Connor & Aaron Irizarry, "Discussing Design — Improving Communication and Collaboration through Critique" (O'Reilly, 2015); Ed Catmull, "Creativity, Inc." (2014) — Pixar Braintrust; Liz Lerman, "Critical Response Process" (2003); owl-listener/designer-skills design-critique (MIT)
tags: [design-critique, feedback, design-review, facilitation, designer, team-ritual, actionable-feedback]
related: [run-heuristic-evaluation, build-design-review-gates, write-design-rationale, write-design-principles]
---

# Run Design Critique

Facilitate a critique that analyses work against its stated objectives, so the designer leaves with specific, prioritized changes rather than a pile of preferences.

## Why This Is Best Practice

**Adopted by:** Regular critique is a core ritual in design teams at product companies and agencies; Pixar's Braintrust institutionalised candid, non-binding peer feedback; Connor & Irizarry's objective-based critique is the widely taught industry method.
**Impact:** Critique catches direction problems while change is cheap; skipping it moves the same problems into stakeholder reviews or production.
**Why best:** Unstructured reviews default to the loudest opinion. Anchoring every comment to the work's objectives, and keeping the decision with the designer, makes feedback useful and keeps ownership clear.

Sources: Connor & Irizarry, *Discussing Design* (2015); Catmull, *Creativity, Inc.* (2014); Lerman, *Critical Response Process* (2003)

## Steps

### 1. Prepare the framing

The designer sends in advance: the problem, target users, objectives, constraints, the stage (exploring vs refining), and the specific feedback wanted ("is the flow order right?" not "thoughts?").

### 2. Pick the right format

- **Desk crit** — 1:1, 15 minutes, early exploration
- **Team crit** — scheduled, 45–60 minutes, 3–6 people
- **Cross-team crit** — fresh eyes on a mature direction
- **Stakeholder review** — decision-oriented; that is approval, not critique — keep it separate

### 3. Run the session

1. **Context (5 min)** — designer restates objectives and the questions they want answered.
2. **Clarify (5 min)** — questions to understand only, no opinions yet.
3. **Critique rounds** — each comment follows: what element → which objective it helps or hurts → why. "The secondary CTA competes with the primary because both are filled; the objective was one clear next step."
4. **Discuss tensions** — where comments conflict, map them back to objectives and principles.
5. **Capture** — a scribe (not the presenter) logs feedback.

### 4. Keep the rules visible

Critique the work, not the person. Describe the effect, don't prescribe the fix unless asked. Separate "I notice" observations from "what if" suggestions. Out-of-scope items go to a parking lot.

### 5. Close with decisions

The designer summarizes what they heard, what they will act on, and what they will not (and why). Feedback is input — the designer owns the next move.

### 6. Follow up

Share the log with owners and dates; schedule a follow-up crit if direction changed significantly. Make critique a recurring ritual, rotate the facilitator.

## Rules

- No critique without stated objectives.
- Every comment links to an objective, user need, or principle.
- Clarifying questions before opinions.
- The presenter does not defend during feedback rounds; they listen and note.
- Critique sessions do not make approval decisions.

## Examples

**Good comment:** "On the pricing page, plan names are the largest text, but the objective was comparing price per seat — the eye lands on names first, so the comparison takes longer."

**Bad comment rewritten:** "I don't like the green" → "The green success color is also used for the primary button, so the confirmation state may read as another action."

## Common Mistakes

- **Design by committee** — treating the crit as a vote.
- **Wrong stage** — pixel feedback on a sketch, or direction feedback on a final.
- **Presenter defends every point** — feedback stops.
- **No capture** — the same issues resurface next week.
- **Mixing critique with stakeholder approval** — people self-censor.

## When NOT to Use

- An expert usability inspection against heuristics — use `run-heuristic-evaluation`.
- A formal sign-off gate — use `build-design-review-gates`.
- Validating with real users — run usability testing instead.
