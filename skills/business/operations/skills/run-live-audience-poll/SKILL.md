---
name: run-live-audience-poll
description: Use when a meeting, workshop, retro, planning session, or training needs the group's view on a choice, estimate, or confidence level — and the usual open discussion lets the most senior or loudest person anchor everyone, splits are hidden by polite agreement, or votes are taken but never change a decision.
source: Daniel Kahneman, Olivier Sibony & Cass Sunstein, "Noise" (2021) — estimate-talk-estimate and independent judgments; RAND Corporation, Delphi method (Dalkey & Helmer, 1963); Dave Gray, Sunni Brown & James Macanufo, "Gamestorming" (2010) — dot voting; Sam Kaner, "Facilitator's Guide to Participatory Decision-Making" (3rd ed., 2014); phuryn/pm-skills live-polls (MIT)
tags: [facilitation, live-polling, dot-voting, confidence-vote, group-decision-making, anchoring-bias]
related: [write-meeting-agenda, run-team-retrospective, run-team-all-hands, build-psychological-safety, run-audience-qa-session]
---

# Run Live Audience Poll

Decide which choice the poll informs and what each result will trigger, collect anonymous votes before any discussion with results hidden until the vote closes, then discuss the spread and record the numbers beside the decision.

## Why This Is Best Practice

**Adopted by:** The Delphi method (RAND, 1950s–60s) and its "estimate–talk–estimate" variant recommended in Kahneman, Sibony and Sunstein's *Noise* collect independent judgments before discussion; dot voting and fist-of-five are standard facilitation techniques in *Gamestorming*, Scrum, and Agile planning practice.
**Impact:** Independent first votes reduce anchoring and herding — once a senior person speaks, others converge on their view, which hides real disagreement and amplifies shared errors. Anonymous confidence votes surface delivery risk that people will not raise aloud.
**Why best:** Open discussion first collects one opinion many times; show-of-hands voting is neither anonymous nor independent. A short, anonymous, pre-committed poll gives a cleaner signal in minutes.

Sources: Kahneman, Sibony & Sunstein, *Noise* (2021); Dalkey & Helmer, RAND (1963); Gray, Brown & Macanufo, *Gamestorming* (2010); Kaner, *Facilitator's Guide* (2014)

## Steps

### 1. List the decisions the session must make

Write one poll per decision. Most sessions need two or three polls, not ten. If a result would change nothing, don't poll.

### 2. Choose the poll type

| Moment | Poll | Example |
|--------|------|---------|
| Shortlist prioritization | Multiple choice, "pick your top 3" (dot voting) | "Which 3 themes for next quarter?" |
| Commit or not | 1–5 confidence (fist of five) | "How confident are we to ship by June 30?" |
| Choose between options | Single choice | "Which onboarding flow do we test first?" |
| Estimate | Single choice with ranges | "Launch-week sign-ups? 0–99 / 100–499 / 500–999 / 1,000+" |
| Check-in, retro | One-word answer | "One word for this sprint" |
| Learning check | Quiz, answer revealed after close | "Which plan includes SSO?" |
| Raising worries | Anonymous Q&A with upvotes, not a poll | Risks people won't say aloud |

### 3. Word it like a survey question

One idea per question, neutral wording, options that cover every answer without overlap, an opt-out when some cannot answer. Ask what happened, not how often: "How many customer calls did you join in the last two weeks?" beats "Often/Sometimes/Rarely."

### 4. Pre-commit what the result decides

Say aloud before voting: "If the median confidence is 2 or lower, we cut scope before committing." Otherwise any result can be explained away.

### 5. Vote first, hidden, anonymous

Launch when the topic comes up, before discussion. Hide live results (live bars pull late voters to the leader). Anonymous by default — especially for confidence, risk, and anything about people.

### 6. Reveal, then discuss the spread

Start with the distribution, not the winner. A 50/50 split or votes at both ends of a scale *is* the finding: ask the extremes to explain. Optionally re-vote after discussion.

### 7. Record result and decision together

Write the numbers in the notes beside the decision they informed — or note the poll changed nothing.

## Rules

- No poll without a decision it informs.
- Independent votes before discussion; results hidden until close.
- Anonymous unless there is a reason for names.
- A room is not a sample: report it as the room's view, not the customer's or company's.
- For dot voting, cap the list (about 8 options) and state the number of picks aloud.

## Examples

**Planning confidence vote:** Before committing to a release date, the lead runs an anonymous 1–5 confidence poll. Results: three 4s, two 2s, three 1s. The 1s explain an unestimated data migration; scope is cut and a re-vote gives median 4.

**Retro prioritization:** Twelve improvement ideas are merged to eight, then everyone picks three. Two items take 70% of votes; those become the actions, owner named in the notes.

## Common Mistakes

- **Discussion first, vote second** — measures persuasion, not independent judgment.
- **Showing live results** while voting is open.
- **Leading or overlapping options** ("1–5 / 5–10").
- **Reporting only the winner** and hiding a split.
- **Treating 12 workshop participants as customer evidence.**

## When NOT to Use

- The question needs population-level data — run a survey.
- Decisions that belong to one accountable owner; a vote creates false shared ownership — use a decision-rights framework.
- Sensitive personnel matters, where even aggregated votes can identify people in a small group.
