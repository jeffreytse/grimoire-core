---
name: run-document-coauthoring-session
description: Use when helping someone draft a substantial document — design doc, decision doc, proposal, PRD, RFC, spec — with an AI assistant or a writing partner, and the usual approach of asking for a full draft up front produces generic filler, misses context only the author has, and needs to be rewritten section by section anyway.
source: Federal Plain Language Guidelines (plainlanguage.gov, 2011) — write for the reader, test with readers; Malte Ubl, "Design Docs at Google" (2020); Amazon narrative memo practice (Bezos shareholder letter, 2017); Jared Bhatti et al., "Docs for Developers" (Apress, 2021); anthropics/skills doc-coauthoring (repository, no per-skill license file)
tags: [document-writing, ai-collaboration, design-docs, proposals, context-gathering, iterative-drafting, technical-writing]
related: [run-document-fresh-reader-test, write-tech-spec, write-prd, write-adr, apply-narrative-memo-discipline, apply-reader-load-reduction, design-documentation-structure]
---

# Run Document Co-Authoring Session

Co-write a document in three stages — transfer the author's context first, then build each section through questions, brainstorm, curation, and surgical edits, and finally test the draft on a reader who has none of that context.

## Why This Is Best Practice

**Adopted by:** Google's design-doc culture and Amazon's narrative memos both treat writing as thinking that happens with reviewers in the loop, section by section; plain-language guidelines and *Docs for Developers* put audience and purpose definition before drafting and reader testing after. Anthropic's doc-coauthoring skill packages the same flow for AI-assisted writing.
**Impact:** Most of what makes a decision doc useful — why alternatives were rejected, political constraints, past incidents — exists only in the author's head. A draft generated before that context is transferred is fluent but generic, and the author spends longer correcting it than writing it.
**Why best:** "Write me a doc about X" skips context transfer and reader validation. One-shot drafts also hide the author's preferences; curating numbered options and giving targeted edit instructions teaches the collaborator the author's style for later sections.

Sources: plainlanguage.gov (2011); Ubl, "Design Docs at Google" (2020); Amazon memo practice; Bhatti et al., *Docs for Developers* (2021); anthropics/skills doc-coauthoring

## Steps

### 1. Offer the workflow, then get meta-context

Briefly offer the staged process; if the author prefers freeform, go freeform. Otherwise ask: document type, primary audience, the impact a reader should come away with, template or required format, constraints.

### 2. Collect an unstructured context dump

Invite everything: background, related threads and docs, rejected alternatives and why, org dynamics, timelines, technical dependencies, stakeholder concerns. Tell the author not to organize it. Pull linked sources directly when tools allow.

### 3. Ask numbered clarifying questions

After the dump, ask 5–10 numbered questions targeted at gaps. Accept shorthand answers ("1 yes, 2 see #infra, 3 no — backwards compat"). Context is sufficient when you can ask about edge cases and trade-offs without needing basics explained.

### 4. Agree the structure and scaffold it

Propose 3–5 sections suited to the doc type if none exists. Create the document with all headings and placeholders so both parties work from one artifact. Start with the section with the most unknowns (usually the core proposal or technical approach); leave the summary for last.

### 5. Build each section in a loop

1. Ask 5–10 questions about what this section needs.
2. Brainstorm 5–20 numbered candidate points, including forgotten context and new angles.
3. Author curates: "keep 1, 4, 7; drop 3 (dupe of 1); merge 11+12" — ask for brief reasons to learn priorities.
4. Ask what's missing.
5. Draft the section into the placeholder.
6. Refine with surgical edits from specific instructions ("cut the third paragraph to two sentences"), not full rewrites. Ask the author to request changes rather than edit directly, so preferences are learned; if they do edit directly, read and adopt their changes.

After three iterations with no substantive change, ask what can be removed without losing anything.

### 6. Whole-document pass

At ~80% complete, re-read everything for flow, contradictions, repetition, generic filler, and sentences that carry no weight.

### 7. Reader-test before sharing

Test the draft on a context-free reader — see `run-document-fresh-reader-test`. Loop back to the weak sections.

### 8. Hand ownership back

The author does a final read, verifies facts and links, and confirms it achieves the intended impact. Suggest appendices for depth instead of bloating the main body.

## Rules

- Context before prose.
- One scaffold, edited in place; never reprint the whole document per change.
- Brainstorm lists live in conversation; only curated content goes in the doc.
- Most-uncertain section first, summary last.
- The author can skip or reshape any stage.
- The author owns the final document.

## Examples

**Decision doc on migrating queues:** Dump reveals a prior failed Kafka migration and a team that distrusts it — context no generic draft would include. The "Alternatives" section brainstorm surfaces 12 points; the author keeps 5 and explains that cost is not the deciding factor, which reshapes the remaining sections.

**Freeform request:** "Just give me a quick one-page RFC draft." Offer the workflow once; author declines; write freeform, still asking 3–4 key context questions.

## Common Mistakes

- **Drafting the full document from the first prompt.**
- **Asking one question at a time** instead of numbered batches.
- **Rewriting whole sections** for small feedback, losing approved text.
- **Starting with the executive summary.**
- **Never cutting** — filler accumulates across iterations.
- **Forcing the process** on an author who wants speed.

## When NOT to Use

- Short messages, emails, or updates — use the specific format skill.
- The author has a complete draft and wants review — use `apply-reader-load-reduction` or a document review.
- Doc type with a mandated template process (`write-tech-spec`, `write-prd`, `write-adr`) — use this workflow inside that template, not instead of it.
