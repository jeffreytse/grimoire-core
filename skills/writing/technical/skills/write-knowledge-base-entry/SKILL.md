---
name: write-knowledge-base-entry
description: Use when a useful answer, decision, fix, or procedure has just emerged in a chat thread, call, support ticket, or AI session and will otherwise be lost — so it needs to be captured as a findable, typed, linked page (how-to, FAQ, decision record, reference, or learning) in the team wiki or docs.
source: Consortium for Service Innovation, "KCS v6 Practices Guide" — Knowledge-Centered Service (capture in the workflow, reuse, improve); Daniele Procida, Diátaxis documentation framework (diataxis.fr); Michael Nygard, "Documenting Architecture Decisions" (2011); GitLab Handbook — "handbook first" documentation; openai/skills notion-knowledge-capture (MIT, Notion Labs)
tags: [knowledge-management, documentation, team-wiki, knowledge-capture, faq, how-to-guide]
related: [design-documentation-structure, write-adr, apply-technical-writing-style, audit-documentation-drift, write-readme]
---

# Write Knowledge Base Entry

Capture knowledge at the moment it is created: decide what type of entry it is, check for an existing page to update, extract the reusable facts in the structure that type demands, record source and owner, and link it where readers will look.

## Why This Is Best Practice

**Adopted by:** Knowledge-Centered Service (KCS) is used by large support organizations to capture solutions as part of resolving each case; GitLab runs "handbook first", documenting answers before sharing them in chat; Diátaxis has been adopted by documentation sets such as Canonical's Ubuntu docs and NumPy to separate tutorials, how-tos, reference, and explanation.
**Impact:** Answers left in chat or private notes must be rediscovered — often by re-asking the same expert. Capturing in the workflow, in a typed and linked page, turns each solved problem into reusable self-service knowledge and reduces repeat questions.
**Why best:** The alternatives — "someone should document this" later, dumping a raw transcript into a wiki, or writing a new page that duplicates an old one — produce no page, an unreadable page, or two contradictory pages.

Sources: KCS v6 Practices Guide; Procida, Diátaxis; Nygard (2011); GitLab Handbook

## Steps

### 1. Decide what is worth capturing

Capture when the knowledge will be needed again by someone else: a repeatable procedure, a non-obvious fix, a decision and its reasons, a recurring question. Skip one-off chatter and anything already well documented upstream — link to it instead.

### 2. Choose the entry type

| Type | Reader's need | Structure |
|------|---------------|-----------|
| How-to | "How do I do X?" | Goal, prerequisites, numbered steps, verification, troubleshooting |
| FAQ | "Why / can I …?" | Question in the asker's words, short answer first, link to depth |
| Decision record | "Why is it this way?" | Context, options considered, decision, consequences, date, decider |
| Reference | "What is the value/setting?" | Tables, exact values, no narrative |
| Explanation / concept | "How does this work?" | Background, model, trade-offs |
| Learning / incident note | "What did we learn?" | What happened, insight, what changes |

One page, one type. If a conversation produced a decision *and* a procedure, write two linked entries.

### 3. Search before writing

Look for an existing page on the topic. Updating beats creating: extend the existing how-to, add the question to the FAQ, or supersede the old decision with a link. Duplicates are how wikis rot.

### 4. Extract and restructure — don't transcribe

Pull out facts, steps, decisions, rationale, and caveats; drop the back-and-forth. Write in the reader's vocabulary (use the words people search with, including error messages verbatim). Put the answer first.

### 5. Add metadata that keeps it trustworthy

Title phrased as the reader's task or question, owner, date, status (draft/verified/deprecated), tags, applicable versions or environments, and links to the source (ticket, thread, PR). Mark unverified steps as such.

### 6. Link it into the graph

Link from the hub or index page readers already use, from related pages, and back to the source thread (post the link there so the next asker finds it). Create follow-up tasks for open questions instead of leaving TODOs in prose.

### 7. Maintain on reuse

Each time someone uses the entry, they fix what was wrong or stale (KCS "improve on reuse"). Review owner-assigned entries on a schedule; deprecate rather than silently delete.

## Rules

- Capture in the workflow, while context is fresh.
- One entry, one type, answer first.
- Update existing pages before creating new ones.
- Every entry has an owner, date, status, and source link.
- Use the reader's search words, including exact error text.

## Examples

**From a support thread:** Two engineers spent an hour finding why staging deploys failed with `x509: certificate signed by unknown authority`. Captured as a how-to: "Fix x509 unknown-authority errors when deploying to staging" — cause (rotated internal CA), three steps to refresh the CA bundle, verification command, owner, link to the thread. Added to the deploy troubleshooting index; posted the link back in the thread.

**From a design discussion:** The team chose PostgreSQL row-level security over per-tenant schemas. Captured as a decision record (context, both options, consequences) and a separate reference page listing the RLS policies.

## Common Mistakes

- **Pasting the transcript** — unreadable and unsearchable.
- **Mixing types** — a tutorial, reference table, and decision in one page serves nobody.
- **Creating a duplicate** instead of updating the existing page.
- **No owner or date** — readers can't judge whether it is still true.
- **Not linking back to the source thread** — the next asker never finds it.

## When NOT to Use

- Restructuring a whole documentation site — use `design-documentation-structure`.
- Formal architecture decisions with a review process — use `write-adr`.
- Personal note-taking systems — use `design-personal-knowledge-management`.
