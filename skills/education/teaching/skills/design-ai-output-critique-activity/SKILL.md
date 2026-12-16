---
name: design-ai-output-critique-activity
description: Use when students accept chatbot answers as authoritative, paste AI text into their work without checking it, or need to develop AI literacy within a subject — design an activity where students use their own subject knowledge and verification strategies to find errors, omissions, overconfidence, and bias in AI-generated output.
source: Caulfield & Wineburg (2023), "Verified — How to Think Straight, Get Duped Less, and Make Better Decisions about What to Believe Online", University of Chicago Press — SIFT; Ennis (1996), "Critical Thinking", Prentice Hall; Ji et al. (2023), "Survey of hallucination in natural language generation", ACM Computing Surveys; Long & Magerko (2020), "What is AI literacy? Competencies and design considerations", CHI; UNESCO (2024), "AI Competency Framework for Students"; GarethManning/education-agent-skills ai-output-critical-audit-designer, ai-expertise-interrogation-designer, ai-hallucination-fact-check-protocol, ai-claim-checker, ai-socratic-dialogue-designer, disciplinary-ai-literacy-sequence-designer, prompt-literacy-sequence-designer (CC BY-SA 4.0)
tags: [ai-literacy, hallucination, fact-checking, critical-thinking, generative-ai, source-evaluation]
related: [apply-lateral-reading, design-ai-use-boundaries-for-assignments, design-media-deconstruction-lesson, apply-critical-thinking-review]
---

# Design AI Output Critique Activity

Give students an AI-generated text on a topic they have studied and a structured protocol to audit it — check claims, sources, reasoning, and what is missing — so they learn where AI is unreliable in their discipline and build the habit of verifying before trusting.

## Why This Is Best Practice

**Adopted by:** UNESCO's AI Competency Framework for Students and national AI literacy initiatives emphasise critical evaluation of AI outputs; Caulfield's SIFT method (Stop, Investigate the source, Find better coverage, Trace claims) is widely taught in university library and digital literacy programmes and extends naturally to AI text.
**Impact:** Large language models produce fluent, confident text that can contain fabricated facts and citations ("hallucination", documented in Ji et al.'s survey). Students with subject knowledge can detect these errors; students without a protocol tend to trust fluency. Critique tasks also act as retrieval and elaboration on the subject content itself.
**Why best:** Telling students "AI makes mistakes" changes little. Having them find the mistakes using their own expertise produces calibrated trust — knowing where AI is useful and where it fails in this subject — which transfers to future use.

Sources: Caulfield & Wineburg (2023); Ennis (1996); Ji et al. (2023); Long & Magerko (2020); UNESCO (2024)

## Steps

### 1. Choose a topic students know well

Critique depends on knowledge. Use content taught recently, where students can spot problems.

### 2. Generate and select the AI output

Prompt an AI tool yourself and save the output (do not rely on live generation — outputs vary). Choose or lightly engineer an output that contains a mix of: correct claims, a factual error, a fabricated or wrong source, an oversimplification, and an omitted perspective. Record the answer key.

### 3. Provide the audit protocol

| Check | Prompt |
|---|---|
| Accuracy | Mark each claim ✓ / ✗ / ? using your notes and course materials. |
| Sources | Do cited sources exist and say what is claimed? (trace them) |
| Reasoning | Are conclusions supported? Any leaps or false causation? |
| Omissions | What does a knowledgeable person know that is missing? Whose perspective is absent? |
| Confidence | Where does the text sound more certain than the evidence allows? |

### 4. Run the audit

Individually first (so each student commits to judgements), then in pairs to compare and resolve disagreements with evidence.

### 5. Verify uncertain claims

For "?" claims, use lateral reading — check trusted external sources rather than asking the AI to verify itself.

### 6. Debrief: map AI's reliability in the subject

Discuss patterns: where was AI accurate (common textbook facts), where did it fail (recent events, local detail, numbers, citations, nuanced interpretation)? Record a class "AI reliability map" for the subject.

### 7. Improve the output

Students rewrite the response correctly, or improve the prompt and compare results, explaining what changed and why.

## Rules

- Use topics students know; critique without knowledge becomes guesswork.
- Fix the AI output in advance and keep an answer key.
- Verify against independent sources, never the same AI.
- Require evidence for every judgement.
- Emphasise calibrated trust, not blanket rejection.

## Examples

**Year 10 biology:** An AI explanation of vaccines contains a correct mechanism, an exaggerated statistic, an invented journal citation, and omits herd-immunity thresholds. Students find the citation does not exist, correct the statistic from the textbook, and add the omitted concept.

**University law seminar:** Students audit an AI summary of a leading case, finding a misattributed holding and a non-existent subsequent case, then discuss why legal citation is a high-risk area for AI use.

## Common Mistakes

- **Using unfamiliar topics**, so students cannot judge.
- **Live AI generation** that produces an output with no errors to find.
- **Asking the AI to check itself.**
- **Only finding factual errors**, ignoring omissions and overconfidence.
- **Ending in "AI is useless"** rather than a nuanced reliability map.

## When NOT to Use

- Students have not yet learned the content — teach it first.
- Setting rules for AI use within an assignment — see `design-ai-use-boundaries-for-assignments`.
- Evaluating human-authored media persuasion — see `design-media-deconstruction-lesson`.
