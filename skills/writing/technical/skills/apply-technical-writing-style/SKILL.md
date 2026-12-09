---
name: apply-technical-writing-style
description: Use when writing or editing technical documentation, READMEs, how-to guides, error messages, runbooks, or agent-facing docs — and the text is wordy, ambiguous, mixes tutorial with reference, uses inconsistent terms, or is hard for non-native English readers and translation tools to follow.
source: Google developer documentation style guide; Microsoft Writing Style Guide; ASD-STE100 Simplified Technical English (ASD, Issue 9, 2025); Daniele Procida, Diátaxis documentation framework; pstack (technical-writing), MIT
tags: [technical-writing, documentation-style, plain-language, simplified-technical-english, global-english, diataxis]
related: [design-documentation-structure, write-readme, write-api-documentation, apply-ai-writing-tell-removal, apply-pyramid-principle, write-agent-instructions]
---

# Apply Technical Writing Style

Write technical documents in layers: choose the right document type (Diátaxis), then write clear sentences (Google/Microsoft style), strict instructions (Simplified Technical English rules), and globally readable English.

## Why This Is Best Practice

**Adopted by:** Google's developer documentation style guide and the Microsoft Writing Style Guide are the most widely followed technical style guides in the software industry; ASD-STE100 Simplified Technical English is mandatory for maintenance documentation in much of the aerospace and defense industry; Diátaxis is used by Canonical (Ubuntu), Django, Cloudflare and many open-source projects to organize documentation.
**Impact:** STE was created because ambiguous English in maintenance manuals caused misunderstandings, especially for non-native readers; its controlled vocabulary and short sentences reduce ambiguity and improve translation. Diátaxis separates tutorials, how-to guides, reference and explanation, so readers find the kind of help they need instead of wading through mixed content.
**Why best:** The alternatives — writing as one would speak, or mixing tutorials, reference and rationale in one page — produce documents that are long, ambiguous and hard to scan or translate. Layered standards make docs faster to use and easier to maintain.

Sources: Google developer documentation style guide (developers.google.com/style); Microsoft Writing Style Guide (learn.microsoft.com/style-guide); ASD-STE100 Simplified Technical English specification; Procida, Diátaxis (diataxis.fr); backnotprop/pstack `technical-writing`

## Steps

### 1. Choose the document type (Diátaxis)

| Type | Reader need | Write |
|------|-------------|-------|
| Tutorial | Learning by doing | A guided lesson with a guaranteed result |
| How-to guide | Completing a task | Steps for one goal, assuming basic knowledge |
| Reference | Looking up facts | Complete, consistent, neutral descriptions |
| Explanation | Understanding why | Background, design rationale, trade-offs |

Keep one type per page; link between them (`design-documentation-structure`).

### 2. Write clear sentences (Google/Microsoft style)

- Second person ("you"), active voice, present tense.
- Lead with what matters; one idea per sentence; short paragraphs.
- Use sentence-case headings, consistent terms (one name per concept), and code formatting for code, commands and file names.
- Put conditions before instructions: "If the build fails, run…".

### 3. Write instructions strictly (STE rules)

- One instruction per sentence; imperative verb first ("Run," "Select," "Copy").
- Keep procedure sentences short (STE limits procedural sentences to 20 words).
- Number steps in order; put the expected result after the step.
- Put warnings before the step they apply to.

### 4. Write for a global audience

Avoid idioms, slang, cultural references and phrasal verbs where a single verb works ("remove," not "get rid of"); spell out abbreviations on first use; avoid ambiguous pronouns ("it," "this") when the referent is unclear.

### 5. Show, don't just tell

Include runnable examples, expected output, and screenshots only where they help. Test every command and code sample.

### 6. Edit and cut

Remove filler and hedging; remove AI-writing tells (`apply-ai-writing-tell-removal`); check terms against a glossary; ask a newcomer or run a readability check.

## Rules

- One Diátaxis type per page.
- Active voice, second person, present tense.
- One instruction per sentence, verb first.
- One term per concept, used consistently.
- No idioms or unexplained abbreviations.
- Test every command and example.

## Examples

**Before:** "Basically, you'll want to go ahead and get the config sorted out first — it should be in the usual place — and then the server can be started up, assuming nothing went wrong." **After (how-to):**
1. Copy `config.example.yaml` to `config.yaml`.
2. Set `database.url` to your database connection string.
3. Run `make serve`. The server starts on port 8080.
If the server does not start, check `logs/server.log`.

## Common Mistakes

- **Mixed document types:** a tutorial interrupted by reference tables and design history.
- **Passive, wordy sentences:** "It is recommended that the cache be cleared."
- **Several actions in one step.**
- **Inconsistent terms:** "workspace," "project" and "space" for one thing.
- **Untested commands:** docs that don't work.

## When NOT to Use

- Marketing copy and persuasive writing — use copywriting skills.
- Organizing a whole documentation site — use `design-documentation-structure` first.
- Executive memos — use `apply-pyramid-principle`.
