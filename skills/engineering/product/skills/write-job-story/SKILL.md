---
name: write-job-story
description: Use when backlog items written as "As a [role], I want..." user stories hide why the need arises — the same persona needs different things in different situations, roles are invented placeholders ("As a user"), or designers and engineers keep asking "when would someone do this?" — and the team wants items framed around situation, motivation, and expected outcome.
source: Alan Klement, "Replacing the User Story with the Job Story" (2013) and "When Coffee and Kale Compete" (2016); Paul Adams / Intercom, "Intercom on Jobs-to-be-Done" (2016); Clayton Christensen et al., "Competing Against Luck" (2016); Gojko Adzic, "Specification by Example" (2011); phuryn/pm-skills job-stories (MIT)
tags: [job-stories, jobs-to-be-done, backlog, acceptance-criteria, product-requirements, situational-context]
related: [write-user-story, apply-jobs-to-be-done, write-prd, design-user-persona]
---

# Write Job Story

Frame a backlog item as "When [situation], I want to [motivation], so I can [expected outcome]," grounded in an observed situation, and give it acceptance criteria that check the outcome is reached in that situation.

## Why This Is Best Practice

**Adopted by:** Intercom introduced job stories to replace persona-based user stories in its product process; Klement's format became the standard way to express Jobs-to-be-Done at the backlog level and is taught alongside user stories in most product management curricula.
**Impact:** Situational framing exposes constraints (time pressure, device, context) that drive design decisions and test cases, and prevents stories built on fictional personas.
**Why best:** User stories anchor on *who*; but the same person has different needs in different contexts, and causality lives in the situation. Job stories keep the user-story virtues (small, testable, conversation-starter) while making the trigger and the success condition explicit.

Sources: Klement (2013, 2016); Intercom, *Intercom on Jobs-to-be-Done* (2016); Christensen et al., *Competing Against Luck* (2016); Adzic, *Specification by Example* (2011)

## Steps

### 1. Collect real situations

Pull triggering situations from interviews, support tickets, session data: what was happening right before the person reached for the product? Note context: time, place, pressure, what they had just done.

### 2. Write the situation specifically

"When [situation]" must describe circumstances, not a persona. Bad: "When I am a manager." Good: "When a report I own fails the night before a board meeting."

### 3. Write the motivation as progress, not a feature

"I want to [motivation]" states what the person is trying to do, independent of UI: "find out which data source broke," not "click a red error banner."

### 4. Write the expected outcome

"So I can [outcome]" names the result that makes them feel the job is done: "fix it or warn the CFO before the meeting." This is what acceptance criteria verify.

### 5. Add acceptance criteria tied to the situation

Use Given/When/Then or a checklist. Include at least one criterion for the situational constraint (e.g., works on mobile, completes within the pressure window) and one for the outcome.

### 6. Check size and independence

Apply INVEST: if a job story needs several releases, split by sub-situation or by outcome step. Keep the design link and evidence source attached.

### 7. Review with the trio

PM, designer, engineer read the story and ask: "Do we know this situation happens? How often? What do people do today instead?" Unknowns become discovery tasks.

## Rules

- Situation, motivation, outcome — all three, every time.
- No personas or job titles in the situation clause unless the role *is* the circumstance.
- No UI or implementation in the motivation clause.
- Every situation is traceable to evidence.
- Acceptance criteria test the outcome, not just the presence of a feature.

## Examples

**User story (before):** "As a restaurant owner, I want a dashboard so that I can see sales."
**Job story (after):** "When I'm deciding at 3pm how much prep to do for dinner, I want to see how tonight compares to the same weekday last month, so I can avoid throwing food away."
Acceptance criteria:
- Given it is before 5pm, when the owner opens the app, then today's projected covers vs. the same weekday average appear on the first screen.
- Loads in under 3 seconds on a phone on kitchen Wi-Fi.
- Shows "not enough history" instead of a projection when fewer than 4 matching weekdays exist.

**Splitting:** "When I'm onboarding a new hire on their first day..." split into "...and need them to access our tools" and "...and need them to meet the team," each with its own outcome.

## Common Mistakes

- **Persona in the "when":** "When I'm a busy mom" — a trait, not a situation.
- **Feature in the "want":** locks the solution before design.
- **Vague outcome:** "so I can be more productive" — untestable.
- **Invented situations** never observed in research.
- **Acceptance criteria that ignore the situation** — the feature passes tests but fails in context.

## When NOT to Use

- Technical tasks with no user situation (infrastructure, refactors) — use a plain task with acceptance criteria.
- Teams already writing strong user stories with context; mixing formats in one backlog adds confusion — see `write-user-story`.
- Strategy-level job discovery — use `apply-jobs-to-be-done`.
