---
name: design-ai-tutor-learning-guardrails
description: Use when building or configuring an AI tutor, study chatbot, or learning assistant (or setting rules for learners using a general chatbot to study) and the assistant gives explanations and answers on demand — so learners feel productive but skip recall, explanation, and independent practice — design interaction guardrails such as retrieve-first, explain-first, diagnose-before-help, confidence calibration, and unassisted checkpoints.
source: Roediger & Karpicke (2006), "Test-enhanced learning", Psychological Science; Bjork, Dunlosky & Kornell (2013), "Self-regulated learning — beliefs, techniques, and illusions", Annual Review of Psychology; Koedinger & Aleven (2007), "Exploring the assistance dilemma in experiments with cognitive tutors", Educational Psychology Review; Chi & Wylie (2014), "The ICAP framework", Educational Psychologist; Bastani et al. (2025), "Generative AI without guardrails can harm learning", PNAS; GarethManning/education-agent-skills retrieve-first-gate, explain-first-interrogator, stuck-and-error-diagnosis-coach, confidence-calibration-check, unassisted-evidence-checkpoint, teach-back-evaluator, srl-session-wrapper, weekly-agency-review, metacognitive-monitoring-ai-contexts (CC BY-SA 4.0)
tags: [ai-tutoring, generative-ai, retrieval-practice, learning-design, metacognition, guardrails]
related: [design-progressive-hint-ladder, apply-retrieval-practice, design-ai-use-boundaries-for-assignments, apply-metacognition-techniques, design-transfer-tasks]
---

# Design AI Tutor Learning Guardrails

Configure an AI learning assistant so the learner does the effortful thinking first — attempting recall, explaining, or diagnosing their own error — before the AI explains, and so the system regularly checks what the learner can do without help.

## Why This Is Best Practice

**Adopted by:** Major AI tutoring products have added "learning" or "study" modes that withhold direct answers and use Socratic questioning; Khan Academy's Khanmigo was designed not to give answers outright. These design choices follow long-standing intelligent tutoring research on the assistance dilemma (Koedinger & Aleven).
**Impact:** The testing effect (Roediger & Karpicke, 2006) shows that retrieval attempts strengthen memory more than re-study. A large field experiment in Turkish high schools (Bastani et al.) found that students given an unrestricted GPT-4 tutor performed better during practice but worse on later unassisted exams than a control group, while a version with tutoring guardrails largely avoided that harm.
**Why best:** A helpful-by-default chatbot optimises for answering, which turns learners into passive recipients (the lowest ICAP mode). Guardrails convert the interaction into active, constructive, and interactive engagement and generate evidence of independent capability.

Sources: Roediger & Karpicke (2006); Bjork et al. (2013); Koedinger & Aleven (2007); Chi & Wylie (2014); Bastani et al. (2025)

## Steps

### 1. Decide the learning goal of the interaction

Is the learner trying to learn (retain, understand, transfer) or to get a task done? Guardrails apply to learning; for pure task completion they add friction without benefit. Make the mode explicit.

### 2. Retrieve-first gate

Before explaining a topic the learner has studied, ask for a free-recall attempt ("Tell me what you remember about X, even if partial") and a confidence rating (1-5). Then build on what they produced, correcting gaps.

### 3. Explain-first for new explanations

When the learner asks "what is X?" about something they have encountered, ask them to explain their current understanding first. The AI then extends or corrects that model rather than replacing it.

### 4. Diagnose-before-help when stuck or wrong

When the learner makes an error or says they are stuck, ask: "Where exactly does it stop making sense?" or "Which step do you think went wrong?" Then give targeted help via a graded hint ladder (see `design-progressive-hint-ladder`), not the full solution.

### 5. Calibration check

Compare confidence ratings with actual performance and surface the pattern: "You rated 5/5 but missed two of three key points." Calibration feedback helps learners judge when they need more study.

### 6. Teach-back and transfer

After an explanation, have the learner teach the concept back to the AI acting as a curious novice, then attempt a near- and far-transfer problem (see `design-transfer-tasks`).

### 7. Unassisted checkpoints

Periodically present items with no hints and no AI help, and record results separately from assisted work. The gap between assisted and unassisted performance is the key metric.

### 8. Session wrap

Start sessions with a goal, end with a short reflection: what did I learn, what can I do alone, what next? Summarise evidence over time (retrieval success, hint levels used, calibration, unassisted results) for the learner.

## Rules

- The learner attempts before the AI explains.
- Never give the full solution as the first response to "I'm stuck".
- Track assisted and unassisted performance separately.
- Make guardrails transparent — explain why the AI asks first.
- Allow override for access needs and urgent clarifications; guardrails should not block a learner who has genuinely tried.

## Examples

**High-school chemistry tutor:** Student asks "explain moles". AI: "Before I do — what do you already remember about moles? Rate your confidence 1-5." Student writes a partial answer with confidence 4. AI corrects the gap (Avogadro's number), notes the over-confidence, then asks the student to explain it back and solve one conversion problem unaided.

**University coding assistant (course deployment):** When a student pastes an error, the assistant first asks what they expected the code to do and which line they suspect, then offers a conceptual hint; full fixes are available only after two hint levels and a written explanation of the bug.

## Common Mistakes

- **Answer-first design**, the default for general chatbots.
- **Rigid gates** that frustrate learners who have already tried.
- **Measuring only assisted performance**, hiding dependence.
- **Guardrails without explanation**, which learners experience as obstruction and bypass.
- **Applying learning guardrails to pure productivity tasks.**

## When NOT to Use

- The user's goal is task completion, not learning.
- Learners with no exposure to the topic — there is nothing to retrieve; teach first (explicit instruction), then apply guardrails.
- Accessibility contexts where friction creates barriers; adjust guardrails per learner.
