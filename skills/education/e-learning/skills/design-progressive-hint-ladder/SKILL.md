---
name: design-progressive-hint-ladder
description: Use when designing help for a tutoring system, AI tutor, online practice platform, or teacher help routine and learners either get stuck with no support or receive the full answer at the first request (and then click through hints without thinking) — design a graded hint sequence from conceptual nudge to near-complete step, with engagement required before each escalation.
source: Wood, Bruner & Ross (1976), "The role of tutoring in problem solving", Journal of Child Psychology and Psychiatry; VanLehn (2011), "The relative effectiveness of human tutoring, intelligent tutoring systems, and other tutoring systems", Educational Psychologist; Koedinger & Aleven (2007), "Exploring the assistance dilemma in experiments with cognitive tutors", Educational Psychology Review; Aleven, McLaren, Roll & Koedinger (2006), "Toward meta-cognitive tutoring — a model of help seeking with a Cognitive Tutor", IJAIED; GarethManning/education-agent-skills progressive-hint-ladder, adaptive-hint-sequence-designer, intelligent-tutoring-dialogue-designer, cognitive-tutoring-architecture-designer (CC BY-SA 4.0)
tags: [hints, intelligent-tutoring, scaffolding, help-seeking, assistance-dilemma, ai-tutoring]
related: [design-ai-tutor-learning-guardrails, design-worked-example-fading-sequence, apply-socratic-questioning, design-online-course]
---

# Design Progressive Hint Ladder

Write a sequence of hints for each problem type that starts with the least help (a question or conceptual nudge) and escalates only as needed to more specific guidance, requiring the learner to act on each hint before getting the next — so help is enough to keep progress going but never removes the thinking.

## Why This Is Best Practice

**Adopted by:** Graded, on-demand hints are a core feature of Carnegie Learning's Cognitive Tutor, ASSISTments, and other intelligent tutoring systems, and are the model for "study modes" in AI tutors. Wood, Bruner and Ross's scaffolding concept — contingent support that reduces the degrees of freedom only as needed — is the theoretical basis.
**Impact:** VanLehn's (2011) review found that step-based tutoring systems with this kind of fine-grained help came close to the effectiveness of human tutors. Help-seeking research (Aleven et al.) found that rapid clicking through hints to the "bottom-out" answer ("gaming the system") is associated with poorer learning.
**Why best:** Koedinger and Aleven's "assistance dilemma" names the trade-off: too much help too soon removes productive effort; too little causes frustration and giving up. A ladder with engagement gates lets each learner receive the minimum effective help.

Sources: Wood, Bruner & Ross (1976); VanLehn (2011); Koedinger & Aleven (2007); Aleven et al. (2006); Baker et al. (2004), "Off-task behavior in the Cognitive Tutor classroom"

## Steps

### 1. Map the problem's steps and likely sticking points

Break the solution into steps (the knowledge components it requires) and identify common errors at each step from student data or teacher experience.

### 2. Write the ladder for each sticking point

| Level | Type | Example (solve 3x + 5 = 20) |
|---|---|---|
| 0 | Diagnostic question | "What are you trying to find? What have you tried?" |
| 1 | Goal / strategy nudge | "What could you do to get the x-term alone on one side?" |
| 2 | Principle reminder | "Whatever you do to one side, you must do to the other." |
| 3 | Specific step hint | "Try subtracting 5 from both sides." |
| 4 | Near-complete step | "3x + 5 − 5 = 20 − 5 → 3x = ___" |
| 5 | Bottom-out (worked step) | Show the step, then give a similar problem to try independently |

### 3. Add an engagement gate between levels

Before escalating, require an action: an attempt, a one-sentence explanation of what the hint suggests, or a choice from options. Disable rapid repeated hint requests (e.g. a short minimum interval or required input).

### 4. Add error-specific feedback

When an answer reflects a known misconception, jump to a hint that addresses that misconception ("It looks like you added 5 instead of subtracting — why might subtracting be needed?").

### 5. Follow every bottom-out with a matched problem

If the learner reached the final level, immediately present an isomorphic problem with the ladder reset, so the worked step becomes a learning opportunity rather than an endpoint.

### 6. Use hint depth as evidence

Record the deepest level reached per problem. Rising independence (lower levels needed over time) shows learning; persistent bottom-outs flag a need for re-teaching.

### 7. Teach help-seeking

Tell learners how the ladder works and encourage them to ask for specific help ("I don't know which operation to do first") rather than "give me the answer".

## Rules

- Start with the least help that could work.
- Require engagement before each escalation.
- The bottom-out answer is always followed by independent practice.
- Error-specific hints beat generic hints.
- Track hint use as learning data, not as failure.

## Examples

**Online geometry platform:** For "find the missing angle", level 1 asks what angle facts apply to triangles; level 2 reminds that angles sum to 180°; level 3 points to the two known angles; level 4 sets up 180 − (50 + 70) = ___. Analytics show learners needing level 4 on more than half of problems are routed to a worked-example review.

**Teacher help routine in class:** Students with a question must first show what they tried; the teacher asks a level-0/1 question and walks away, returning later rather than solving the problem for them.

## Common Mistakes

- **First hint gives the answer.**
- **Generic hints** ("read the question again") that do not respond to the learner's error.
- **No gate**, allowing click-through to the answer.
- **Bottom-out with no follow-up problem.**
- **Penalising hint use**, which discourages legitimate help-seeking.

## When NOT to Use

- Complete novices with no schema — start with worked examples (see `design-worked-example-fading-sequence`).
- Open-ended creative or discussion tasks without solution steps — use Socratic questioning.
- Summative assessments, where hints would invalidate the evidence.
