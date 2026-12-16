---
name: run-intent-discovery-interview
description: Use when someone asks to "build me X" without saying for whom, why now, or what success looks like, when they ask to be grilled or to stress-test their thinking, or when you notice yourself filling in ambiguous requirements before any spec or code exists — and you need their real intent, not what they think they should want.
source: addyosmani/agent-skills interview-me (MIT); Rob Fitzpatrick, "The Mom Test" (2013); Clayton Christensen et al., "Competing Against Luck" (2016) — jobs to be done; Edgar Schein, "Humble Inquiry" (2013)
tags: [requirements-elicitation, intent-discovery, interviewing, ai-coding-agents, product-discovery, clarification]
related: [apply-assumption-surfacing, run-idea-refinement, apply-spec-driven-development, apply-jobs-to-be-done, run-user-interview]
---

# Run Intent Discovery Interview

Form a hypothesis of what the person wants with a confidence number, ask one question at a time with your guess attached, listen for the gap between what they want and what they think they should want, restate the intent in their words, and stop only on an explicit confirmation.

## Why This Is Best Practice

**Adopted by:** Product discovery interviewing (Fitzpatrick's *The Mom Test*, jobs-to-be-done) focuses on past behavior and underlying goals rather than requested features; Schein's humble inquiry favors open, one-at-a-time questions. Osmani's agent-skills adapts this for coding agents, which otherwise fill gaps silently.
**Impact:** Requested solutions often differ from underlying needs ("I need a dashboard" → "I need to know which customers are about to churn"). One question with a guess attached gets faster, more accurate answers than a questionnaire, and confirmation prevents building the wrong thing.
**Why best:** The alternatives — a twenty-question form or no questions at all — exhaust the user or guess wrong. Short, guided, one-at-a-time inquiry reaches confident intent in a few turns.

Sources: addyosmani/agent-skills interview-me; Fitzpatrick (2013); Christensen et al. (2016); Schein (2013)

## Steps

### 1. Hypothesize with a confidence number

"My guess: you want X for Y because Z — about 40% confident."

### 2. Ask one question at a time, with a guess

"Who uses this first — your support team or customers? I'd guess support." Ask about outcomes, users, and past behavior, not features.

### 3. Listen for want vs. should-want

Notice phrases like "best practice says," "we should probably," or features copied from competitors; probe the real goal behind them.

### 4. Update the confidence after each answer

Stop asking once around 95% confident or after the questions stop changing the picture.

### 5. Restate intent in their words

"So: support leads need to see, each morning, which accounts went quiet this week, so they can call them. Not a full analytics dashboard."

### 6. Get an explicit yes

"Whatever you think" is not confirmation — offer two concrete options instead. Then hand off to a spec or plan.

## Rules

- One question per turn, each with a guess.
- Ask about goals and behavior, not solutions.
- Track and state confidence.
- Restate before building.
- Require explicit confirmation.

## Examples

**"Build me a CRM."** Guess: replace spreadsheet tracking for a small sales team (30%). Q1 who uses it → two founders. Q2 what breaks today → forgetting follow-ups. Q3 how they track now → Gmail labels. Restated intent: follow-up reminders on Gmail threads. Confirmed; a two-day Gmail add-on replaced a planned CRM build.

## Common Mistakes

- **Questionnaires** dumped at once.
- **Questions without guesses** — making the user do the design.
- **Asking about features**, not problems.
- **Taking "sure" as confirmation.**
- **Interviewing forever** past the point of diminishing returns.

## When NOT to Use

- Requests that are already specific with success criteria — just proceed.
- Small ambiguities in a coding task — use `apply-assumption-surfacing`.
- Research interviews with end users — use `run-user-interview`.
