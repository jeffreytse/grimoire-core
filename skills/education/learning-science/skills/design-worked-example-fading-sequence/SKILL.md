---
name: design-worked-example-fading-sequence
description: Use when teaching novices a procedure or problem type (algebra, physics problems, code tracing, essay structure, accounting entries) and students either flounder on independent problems straight after the explanation or copy worked examples without being able to solve problems alone — design a sequence that moves from fully worked examples through completion problems to independent practice, removing steps as competence grows.
source: Sweller & Cooper (1985), "The use of worked examples as a substitute for problem solving in learning algebra", Cognition and Instruction; Renkl & Atkinson (2003), "Structuring the transition from example study to problem solving", Educational Psychologist; Kalyuga, Ayres, Chandler & Sweller (2003), "The expertise reversal effect", Educational Psychologist; Atkinson, Derry, Renkl & Wortham (2000), "Learning from examples", Review of Educational Research; GarethManning/education-agent-skills worked-example-fading-designer, worked-example-to-problem-solving-transition-designer, digital-worked-example-sequence, fading-manager (CC BY-SA 4.0)
tags: [worked-examples, backward-fading, completion-problems, expertise-reversal, cognitive-load, procedural-learning]
related: [design-cognitive-load-reduction, design-self-explanation-prompts, design-erroneous-example-task, apply-interleaving, apply-retrieval-practice]
---

# Design Worked-Example Fading Sequence

Sequence practice so novices first study complete solutions, then complete partially worked problems with progressively more steps removed, and finally solve problems unaided — so the scaffold fades exactly as fast as competence grows.

## Why This Is Best Practice

**Adopted by:** The worked-example effect is one of the most replicated findings in cognitive load theory research (Sweller and colleagues since 1985) and is the basis of the "provide models" principle in Rosenshine's Principles of Instruction, the UK EEF guidance on cognitive science in the classroom, and US IES practice guide "Organizing Instruction and Study to Improve Student Learning" (Pashler et al., 2007), which recommends alternating worked examples with problems.
**Impact:** For novices, studying worked examples produces better problem-solving performance with less study time than solving equivalent problems unaided, because problem solving by means-ends search consumes working memory that could otherwise build schemas. Backward fading (removing the last step first) has outperformed abrupt example-to-problem transitions in Renkl and Atkinson's experiments.
**Why best:** The two failure modes it prevents are both common: throwing novices into problem solving (overload, guessing, entrenched errors) and leaving advanced learners on full examples (expertise reversal — redundant guidance that now hurts). Fading resolves both by making guidance contingent on demonstrated competence.

Sources: Sweller & Cooper (1985); Renkl & Atkinson (2003); Kalyuga et al. (2003); Atkinson et al. (2000); Pashler et al., IES Practice Guide (2007)

## Steps

### 1. Decompose the target procedure into steps

Write the expert solution and break it into 4-8 meaningful subgoals (e.g. "identify knowns", "choose the equation", "isolate the variable", "check units"). Label each subgoal — labelled subgoals help learners see the structure that transfers across surface variations.

### 2. Write 2-3 fully worked examples

Each shows every step with the subgoal label and a brief reason. Vary surface features (context, numbers) while holding the deep structure constant, so learners do not latch onto superficial cues. Integrate text with diagrams rather than splitting attention across the page.

### 3. Pair each example with a self-explanation prompt

Ask "Why is this step done?" or "Which principle justifies this?" after key steps. Passive reading of examples gives much weaker effects than explaining them (see `design-self-explanation-prompts`).

### 4. Build the completion-problem ladder (backward fading)

| Stage | What learner sees | What learner does |
|---|---|---|
| Example | All steps solved | Study + explain |
| Fade 1 | All but the last step | Complete final step |
| Fade 2 | First half solved | Complete second half |
| Fade 3 | Only first step solved | Complete the rest |
| Problem | Problem statement only | Solve independently |

Remove steps from the end first (backward fading); learners then practise the earliest, most structural steps last, after they have seen them modelled many times.

### 5. Set fading criteria

Move a learner to the next stage only after success on the current stage (e.g. two consecutive correct completions). If they fail, drop back one stage rather than re-explaining from scratch. In digital delivery, automate this; in class, use mini-whiteboards or a quick check.

### 6. Add variation once independent

When students can solve the basic type unaided, mix in other problem types (see `apply-interleaving`) and spaced retrieval so they practise choosing the procedure, not only executing it.

### 7. Make fading visible to learners

Tell learners which stage they are on and why the scaffold is being removed. Visible fading builds confidence and discourages dependence on the scaffold.

## Rules

- Worked examples are for novices; check prior knowledge before using them with advanced learners (expertise reversal).
- Every example must be studied actively — pair with a prompt or a matched problem.
- Fade one step at a time; never jump from full example to independent problem.
- Fade on evidence of success, not on a fixed calendar.
- Hold deep structure constant within a sequence; vary surface features.

## Examples

**Algebra (Year 8, solving two-step equations):** Example 1 fully solved with labels "undo addition", "undo multiplication", "check". Example 2 with different numbers and a word-problem context. Fade 1: only "check" is blank. Fade 2: "undo multiplication" and "check" blank. Fade 3: only the equation given with subgoal labels as prompts. Students who complete Fade 3 correctly twice move to unlabelled independent problems mixed with one-step equations.

**Introductory programming (tracing a loop):** A trace table fully filled for a `for` loop, then the same structure with the last two rows blank, then half blank, then an empty table. The online module only unlocks the next fade after a correct submission.

## Common Mistakes

- **Example then worksheet** — one demonstration followed by 20 independent problems, which overloads novices.
- **Examples that differ only in numbers** — learners learn a template, not the principle.
- **Passive example study** — no self-explanation or matched problem, so attention drifts.
- **Fading on schedule** — the whole class moves on regardless of who has mastered the stage.
- **Keeping examples for experts** — confident learners find them redundant and perform worse.

## When NOT to Use

- Learners already have the relevant schema — use problem solving and retrieval instead.
- The goal is open-ended exploration of a concept where generating attempts first adds value — use `apply-productive-failure-technique`, then consolidate with examples.
- Ill-structured tasks with no stable solution procedure; use modelled exemplars and criteria instead.
