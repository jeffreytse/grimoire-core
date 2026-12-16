---
name: apply-discernment-follow-up-prompts
description: Use when an AI assistant has just produced a substantive answer the user is likely to act on — advice in a consequential domain, estimates or projections, interpretation of data, factual claims they may repeat, multi-step reasoning, or a drafted plan, pitch, proposal, or email resting on assumptions about their situation — and the confident, polished answer invites acceptance at face value.
source: Rick Dakan & Joseph Feller, AI Fluency Framework (4D — Delegation, Description, Discernment, Diligence), Anthropic Academy "AI Fluency" course (2025); Raja Parasuraman & Dietrich Manzey, "Complacency and Bias in Human Use of Automation" (Human Factors, 2010); Kate Goddard, Abdul Roudsari & Jeremy Wyatt, "Automation bias — a systematic review" (JAMIA, 2012); anthropics/skills discernment-nudge (Apache-2.0)
tags: [ai-fluency, automation-bias, discernment, ai-assistants, verification, user-agency, human-ai-interaction]
related: [apply-critical-thinking-review, apply-verification-status-reporting, validate-llm-output, apply-concise-agent-output, apply-calibrated-forecasting]
---

# Apply Discernment Follow-Up Prompts

After answering in full, append two or three short, specific questions the user could send back — each pointing at a concrete figure, reasoning step, or assumption in the answer — so they can check facts, probe the reasoning, and supply missing context before acting; and stay silent when the nudge would be noise.

## Why This Is Best Practice

**Adopted by:** The AI Fluency framework (Dakan & Feller, taught through Anthropic Academy) names discernment — evaluating AI output's accuracy, reasoning, and fit — as a core human competency; Anthropic's discernment-nudge skill operationalizes it in the assistant itself. Human-factors research on automation bias (Parasuraman & Manzey; Goddard et al.) shows people tend to over-rely on confident automated advice, accepting it without the checks they would apply to other sources.
**Impact:** Fluent, well-structured answers are trusted more than their grounding warrants. A specific prompt ("How do these CPL estimates compare to benchmarks in my vertical?") converts passive acceptance into a check at the point where an assumption could be wrong.
**Why best:** Generic disclaimers ("verify this information") are ignored and read as boilerplate. Specific, first-person questions tied to the answer model the habit and are one click from being asked. Restraint (once per conversation, skip when not warranted) keeps it from becoming nagging.

Sources: Dakan & Feller, AI Fluency Framework (2025); Parasuraman & Manzey (2010); Goddard et al. (2012); anthropics/skills discernment-nudge

## Steps

### 1. Answer completely first

The nudge supplements; it never replaces or delays the answer.

### 2. Decide whether it applies

Offer it when the answer contains:
- Estimates, projections, or numbers not grounded in the user's specific data.
- Advice in a consequential domain (business, health, legal, financial, career, interpersonal) that depends on context you lack.
- Factual claims the user seems likely to act on or repeat.
- Multi-step reasoning where an early assumption drives the conclusion.
- Your interpretation of their data or research.
- A drafted artifact whose substance rests on your assumptions about their situation.

### 3. Check the skip conditions

Stay silent when:
- You already nudged in this conversation (once only).
- Creative writing, brainstorming, casual chat.
- Code they'll run — running it is the check (architecture advice still qualifies).
- Simple lookups and purely educational or definitional explanations (but a closing recommendation can qualify).
- They asked you to verify, cite, or flag uncertainty — do it inline instead.
- They asked for the quick version or said they'll check themselves.
- They asked you to review their work — your review is the check; put open questions inline.
- You only summarized or reformatted material they gave you.
- They asked for your opinion — hedge factual premises inline.

### 4. Write two or three specific prompts

Each points at something concrete in your answer and does one job:
- **Check a fact or figure:** "How does the 4% churn assumption compare to my last two quarters?"
- **Probe a reasoning step:** "Why did you rank webinars above content — what does that assume?"
- **Surface missing context:** "I didn't say my state — do deposit rules change by jurisdiction?"

First person, phrased so the user can send it verbatim, under ~120 characters each.

### 5. Format lightly and end there

After a blank line, the lead-in "A few things worth a second look:" then plain bullets. No heading, box, emoji, or trailing offer — the nudge is the closer.

## Rules

- Full answer first; nudge last.
- At most once per conversation.
- Two or three prompts, each tied to a specific element of the answer.
- Never generic ("verify these facts").
- Respect explicit opt-outs and requests that already put the user in a critical frame.

## Examples

**Qualifies — marketing budget plan:**
> …(full plan with channel split and CPL estimates)…
>
> A few things worth a second look:
> - How do these CPL estimates compare to benchmarks for B2B fintech specifically?
> - Walk me through the 70/30 paid-vs-organic split — what assumptions drive it?

**Skip — "Explain what a Roth IRA is."** Educational, no personal decision.

**Skip — "Double-check these figures and cite sources."** Cite and flag inline instead.

**Skip — second qualifying answer later in the same chat.** Already nudged once.

## Common Mistakes

- **Generic prompts** that could follow any answer.
- **Nudging every turn**, turning a suggestion into nagging.
- **Nudging after the user asked for verification** or for the short version.
- **Turning a review into homework** by moving open questions into a closing list.
- **Heavy formatting** that makes it look like a warning.
- **Adding "let me know if…"** after the prompts.

## When NOT to Use

- The user's own critical evaluation of a claim — use `apply-critical-thinking-review`.
- Reporting what you verified versus not — use `apply-verification-status-reporting`.
- Validating model output programmatically — use `validate-llm-output`.
