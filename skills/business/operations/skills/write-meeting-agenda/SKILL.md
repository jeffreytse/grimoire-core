---
name: write-meeting-agenda
description: Use when preparing a meeting — a decision review, status sync, planning session, or customer call — and the draft agenda is a list of topic nouns ("Q3 roadmap", "hiring") with no stated outcome, owners, timeboxes, or pre-read, so the meeting is likely to run long and end without decisions.
source: Steven G. Rogelberg, "The Surprising Science of Meetings" (Oxford University Press, 2019); Roger Schwarz, "How to Design an Agenda for an Effective Meeting" (Harvard Business Review, 2015); Andrew S. Grove, "High Output Management" (1983) — process- vs. mission-oriented meetings; Amazon narrative memo / silent-reading practice (Jeff Bezos, 2017 Letter to Shareholders); openai/skills notion-meeting-intelligence (MIT, Notion Labs)
tags: [meeting-agenda, pre-read, decision-making, meeting-preparation, facilitation, timeboxing]
related: [design-team-meeting-structure, write-follow-up-confirmation, run-operational-review, apply-pyramid-principle, write-adr]
---

# Write Meeting Agenda

Turn a meeting request into an outcome-driven agenda and pre-read: state the meeting's purpose and the decisions it must produce, phrase each item as a question with an owner, timebox, and expected output, attach the context attendees need, and plan how decisions and actions will be captured.

## Why This Is Best Practice

**Adopted by:** Rogelberg's research-based guidance (agenda items framed as questions, purpose-first invitations) and Schwarz's HBR agenda design are widely taught in management programs; Amazon replaces slide decks with narrative pre-reads read at the start of meetings; Grove's distinction between process and mission meetings underpins most operating cadences.
**Impact:** An agenda framed around decisions and questions lets attendees decide whether they are needed, prepare the right input, and lets the facilitator know when an item is done. Pre-reads move information transfer out of the meeting so live time is spent on discussion and decisions.
**Why best:** Topic-only agendas invite open-ended discussion with no completion criterion; meetings without pre-reads spend most of their time presenting; items without owners and timeboxes let one topic consume the hour.

Sources: Rogelberg, *The Surprising Science of Meetings* (2019); Schwarz, HBR (2015); Grove, *High Output Management* (1983); Amazon 2017 shareholder letter

## Steps

### 1. Decide whether a meeting is needed

Ask: what outcome requires synchronous discussion? Status that only flows one way can be a written update. If no decision, alignment, or real-time problem-solving is required, propose an async alternative.

### 2. Write the purpose and desired outcomes

One sentence for purpose, then the concrete outputs: "Decide between vendor A and B", "Agree on the launch date", "Identify top three risks with owners". Put this at the top of the invite.

### 3. Pick the format by meeting type

| Type | Core sections |
|------|---------------|
| Decision | Context, options with trade-offs, recommendation, decision criteria, decision owner |
| Status / ops review | Metrics vs. targets, exceptions only, blockers, asks |
| Planning | Goals, capacity, candidate work, dependencies, commitments |
| Retro | What happened, what helped, what hurt, actions |
| 1:1 | Report's topics first, feedback, growth |
| Brainstorm | Problem statement, constraints, diverge, converge, next step |

### 4. Gather context before writing

Collect prior notes, open action items, related specs, metrics, and previous decisions. Record unresolved questions and known risks. Cite sources with links; separate facts from opinions.

### 5. Write each item as a question with owner, time, and output

```
1. Which vendor do we sign for EU payments? (Priya, 20 min) → Decision
2. What blocks the May 12 launch? (Tom, 10 min) → Risk list with owners
```

Order items by importance, not by habit — the decision that matters most goes first, while attention is highest. Leave buffer; total timeboxes under the meeting length.

### 6. Write the pre-read

A short narrative (one to two pages for most meetings): context, data, options, recommendation, and the specific questions for attendees. Send it early enough to be read, or reserve the first minutes for silent reading.

### 7. Right-size attendance

Invite decision-makers and people with required input; mark others optional and promise notes. Name the decision owner and facilitator.

### 8. Plan capture and follow-up

Assign a note-taker. Plan a closing segment to read back decisions, action items (owner + due date), and open questions. Send them the same day (see `write-follow-up-confirmation`) and carry open actions into the next agenda.

## Rules

- Purpose and desired outcomes at the top.
- Items are questions with an owner, timebox, and expected output.
- Most important item first.
- Information transfer goes in the pre-read, not the meeting.
- Every meeting ends with decisions, owners, and dates read back.

## Examples

**Before:** "Agenda: Payments update, Q3 roadmap, AOB."
**After:** "Purpose: choose an EU payment provider and confirm launch timing. Outcomes: signed-off vendor; launch date or list of blockers with owners. Pre-read: 1-page comparison (fees, coverage, integration effort), recommendation: Vendor B. 1) Which vendor do we sign? (Priya, 20 min → decision, decided by CFO) 2) What blocks the May 12 launch? (Tom, 15 min → risks with owners) 3) Read-back of decisions and actions (5 min)."

## Common Mistakes

- **Topic nouns instead of questions** — no way to know when an item is finished.
- **Presenting the pre-read live** — wastes the synchronous time.
- **Status items first** — the decision gets the rushed last ten minutes.
- **No decision owner** — discussion ends in "let's take it offline".
- **No read-back** — attendees leave with different understandings.

## When NOT to Use

- Designing the overall meeting cadence of a team — use `design-team-meeting-structure`.
- Capturing outcomes after an unplanned conversation — use `write-follow-up-confirmation`.
- Board meetings with governance requirements — use `design-board-meeting-process`.
