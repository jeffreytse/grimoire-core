---
name: run-document-fresh-reader-test
description: Use when a design doc, proposal, spec, runbook, or announcement is about to be shared and its authors (human or AI) have so much shared context that they can no longer see what a newcomer would misread — undefined terms, missing rationale, contradictions, or answers that exist only in the authors' heads.
source: Menno de Jong and Peter Jan Schellens, reader-focused document evaluation research (Journal of Business and Technical Communication, 1997; IEEE Transactions on Professional Communication, 2000); Federal Plain Language Guidelines (plainlanguage.gov, 2011) — test your document; Steve Krug, "Rocket Surgery Made Easy" (2009); anthropics/skills doc-coauthoring (repository, no per-skill license file)
tags: [document-testing, reader-testing, curse-of-knowledge, plain-language, technical-writing, ai-subagents, documentation-quality]
related: [run-document-coauthoring-session, apply-reader-load-reduction, write-tech-spec, design-documentation-structure, write-readme, apply-adversarial-verification]
---

# Run Document Fresh Reader Test

Before sharing a document, predict the questions real readers will bring to it, have a reader with no prior context answer them from the document alone, and fix every place the reader got wrong, guessed, or had to assume.

## Why This Is Best Practice

**Adopted by:** Plain-language programs (US federal guidelines, UK Government Digital Service) require testing documents with representative readers; reader-focused evaluation methods (de Jong & Schellens) and lightweight usability testing (Krug) show that a few test readers find most comprehension problems authors cannot see. Anthropic's doc-coauthoring workflow uses a context-free model instance as the test reader because many readers now consume documents by asking an AI about them.
**Impact:** Authors suffer the curse of knowledge — they mentally fill gaps the text leaves open. A fresh reader surfaces undefined acronyms, unstated assumptions, and contradictions before they cost a review cycle or a wrong implementation.
**Why best:** Peer review by co-authors or teammates who were in the discussion repeats the same blind spots. A reader with only the document tests the document, not the team's memory.

Sources: de Jong & Schellens (1997, 2000); plainlanguage.gov (2011); Krug, *Rocket Surgery Made Easy* (2009); anthropics/skills doc-coauthoring

## Steps

### 1. Predict 5–10 reader questions

Write the questions real readers will arrive with: "What are we deciding?", "Why not option B?", "What changes for my team?", "When does this ship?", "Who approves?" Include questions a reader would type into a search box or an AI assistant to find or understand the doc.

### 2. Recruit a reader with zero context

- **AI:** a fresh subagent or new chat given only the document text — no conversation history, no linked context.
- **Human:** someone from the target audience who was not in the discussions.

### 3. Ask the questions, plus three probes

For each question, ask for the answer, anything ambiguous, and what the doc assumes the reader already knows. Then ask:
- "What in this document might be ambiguous or unclear?"
- "What knowledge does it assume?"
- "Are there internal contradictions?"

### 4. Score against the authors' intended answers

Mark each answer correct, wrong, or guessed. A guessed-right answer is still a gap.

### 5. Fix the text, not the reader

Define terms, add the missing rationale, resolve contradictions, move key answers higher. Add alt-text to images — an AI reader can't see them. Push depth into appendices rather than bloating the body.

### 6. Re-test with a new fresh reader

Reusing the same reader leaks the earlier answers. Repeat until answers are consistently correct and no new gaps appear.

## Rules

- The reader gets only the document.
- Questions come from the audience's needs, not from the doc's headings.
- Guessing counts as failure.
- Fix the document; never explain the answer to the reader instead.
- Use a new reader for each round.

## Examples

**Design doc:** Fresh-reader answers "Why not Postgres logical replication?" with "Not discussed." The team had rejected it in a meeting for licensing reasons; a two-sentence "Alternatives considered" entry fixes it.

**Runbook:** Reader asks what "the bastion" is and assumes production access is already granted. Steps 1–2 now name the host and link the access request.

**Announcement:** Reader concludes the change affects all customers; intent was EU tenants only. Scope moved into the first sentence.

## Common Mistakes

- **Testing with a co-author** or a model that saw the drafting conversation.
- **Leading questions** that contain the answer.
- **Only asking "is this clear?"** — readers say yes; specific questions reveal misunderstanding.
- **Accepting guesses** as passes.
- **Re-testing with the same reader** after fixes.

## When NOT to Use

- Short messages whose readers can just ask a follow-up.
- Formal usability testing of a product UI — use a usability study.
- Line-level clarity edits on prose — use `apply-reader-load-reduction`.
