---
name: write-effective-help-question
description: Use when you need an answer or help from someone else — a manager, expert, colleague, online forum, support team, or AI assistant — and your questions tend to get ignored, misunderstood, or answered with "it depends" or "what do you mean?", because the problem, context, or the kind of answer you want isn't clear.
source: Eric S. Raymond & Rick Moen, "How To Ask Questions The Smart Way" (2001–2014); Stack Overflow Help Center, "How do I ask a good question?" and "How to create a Minimal, Reproducible Example"; Barbara Minto, "The Pyramid Principle" (1987) — SCQA
tags: [asking-questions, help-request, problem-statement, context-setting, scqa, workplace-communication]
related: [apply-5w2h-analysis, apply-mece, design-issue-tree, apply-pyramid-principle, apply-active-questioning-technique, write-self-introduction]
---

# Write Effective Help Question

Before asking, define the problem and check what you already know; then give the right context, state the question clearly and politely, and say what kind of answer you need — so the other person can help quickly.

## Why This Is Best Practice

**Adopted by:** Raymond and Moen's "How To Ask Questions The Smart Way" is the long-standing reference in open-source communities, and Stack Overflow's guidance on good questions and minimal reproducible examples is enforced across the Stack Exchange network. Corporate IT support, customer-service ticket templates, and internal escalation formats use the same elements: what you tried, what you expected, what happened, and context.
**Impact:** Studies of Stack Overflow have found that unanswered questions are disproportionately unclear, too vague, or missing the information needed to answer (e.g., Asaduzzaman et al., Mining Software Repositories 2013). Well-formed questions reduce back-and-forth: the helper can answer in one reply instead of several rounds of clarification.
**Why best:** The alternative — asking the first thing that comes to mind ("it doesn't work, any ideas?") — shifts the work of understanding the problem onto the helper, who may give up or answer the wrong question. Structured questions respect the helper's time and get faster, more precise answers.

Sources: Raymond & Moen, "How To Ask Questions The Smart Way" (catb.org); Stack Overflow Help Center; Asaduzzaman, Mashiyat, Roy & Schneider, "Answering Questions about Unanswered Questions of Stack Overflow," MSR (2013); Minto, "The Pyramid Principle" (1987)

## Steps

### 1. Clarify the problem — "What is the question?"

Self-check first: search, read the docs, try the obvious fixes, and note what you found. Break the problem down (`design-issue-tree`, `apply-mece`) and check completeness with 5W1H (`apply-5w2h-analysis`). Identify the one specific thing you don't know.

### 2. Gather the situation — "What's going on?"

Collect the context in order: background (goal, environment, constraints) → the key point (where exactly it goes wrong or what decision is stuck) → details (steps taken, timeline, exact error messages, data, examples). Include only what helps answer.

### 3. Express it clearly — "Can I say it plainly?"

- **Polite:** acknowledge the helper's time; no demands or urgency claims unless real.
- **Plain:** avoid unexplained jargon and internal abbreviations; adapt to the helper's background and culture.
- **Precise:** use SCQA — Situation (one line), Complication (what's wrong), Question (one specific question), and your current Answer/hypothesis if you have one.
- Use a specific title or first line: "Monthly report totals don't match finance by ~3% since March" — not "Help with report."

### 4. Guide toward the answer you need — "What answer do I want?"

Say what you want: a yes/no decision, a recommendation between options, an explanation, a pointer to a resource, or a review. Adapt to who you're asking (expert, manager, peer, AI), their role, and the setting (chat, email, meeting). Offer options when asking a busy decision-maker: "Should we do A (faster) or B (cheaper)? I recommend A."

### 5. Follow up

Answer clarifying questions quickly, report back what worked, and thank the helper. Close the loop publicly in forums so others benefit.

## Rules

- Do your own search and attempts first, and say what you tried.
- Ask one specific question per message (or number them).
- Give background, the key point, then details — in that order.
- Include exact errors, data or examples instead of descriptions of them.
- State the kind of answer you need.
- Follow up and report the outcome.

## Examples

**Bad:** "The dashboard is broken, can you look?"

**Good (to a data engineer):** "Situation: the sales dashboard feeds the monthly board report. Complication: since 1 March, total revenue is ~3% lower than finance's ledger; refunds look double-counted (see query and sample rows attached). I've checked the date filters and currency conversion. Question: is the refunds table joined twice in the revenue model? If yes, I can fix it — I just need a yes/no and which model owns refunds."

## Common Mistakes

- **No self-check:** asking what the first search result answers.
- **Missing context:** helpers must guess the environment or goal.
- **Describing errors instead of pasting them:** "it gives some error."
- **Several questions mixed together:** the helper answers one and misses the rest.
- **Unclear desired answer:** you get an explanation when you needed a decision.
- **Vanishing after the answer:** no thanks, no report back.

## When NOT to Use

- Questions meant to draw out the other person's thinking (coaching, interviews) — use `apply-active-questioning-technique`.
- Urgent safety incidents — escalate immediately, details later.
- Casual social questions where structure would feel stiff.
