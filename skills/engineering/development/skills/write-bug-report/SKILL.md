---
name: write-bug-report
description: Use when filing a bug or issue from raw material — a pasted error, a voice note, a screenshot, a Slack thread, or "it just broke" — and the report needs to let someone who wasn't there reproduce, prioritize, and fix the problem without a round of follow-up questions.
source: Simon Tatham, "How to Report Bugs Effectively" (1999); Mozilla, "Bug Writing Guidelines" (developer.mozilla.org / bugzilla.mozilla.org); GitHub Docs, "Configuring issue templates for your repository"; microsoft/skills github-issue-creator (MIT)
tags: [bug-report, issue-tracking, reproduction-steps, github-issues, defect-reporting, technical-writing]
related: [triage-bug-report, write-regression-test, bisect-regression, write-knowledge-base-entry]
---

# Write Bug Report

Turn messy observations into an issue with one precise summary, minimal reproduction steps, expected versus actual behavior, the environment, verbatim evidence, and an honest impact rating — so the reader can act without asking you anything.

## Why This Is Best Practice

**Adopted by:** Mozilla's Bug Writing Guidelines and Simon Tatham's widely cited essay both converge on the same structure (summary, steps, expected, actual, environment); GitHub, GitLab, and Jira issue templates bake those fields in; Microsoft publishes the same structure as an agent skill for turning notes into issues.
**Impact:** A report the developer can reproduce on the first try gets fixed; one that needs three clarifying round-trips often stalls or is closed as "cannot reproduce." Separating observation from interpretation keeps a wrong guess about the cause from sending the fixer down the wrong path.
**Why best:** Free-form reports mix what happened, what the reporter thinks caused it, and how annoyed they are. A fixed structure forces the facts out, makes duplicates easy to spot, and lets triage rate severity from evidence instead of tone.

Sources: Tatham, "How to Report Bugs Effectively"; Mozilla, "Bug Writing Guidelines"; GitHub Docs, issue templates; microsoft/skills github-issue-creator

## Steps

### 1. Extract facts from the raw input

Read the note, log, or transcript and pull out: what the person did, what they expected, what happened instead, when, where (product, version, region, browser/OS), how often, and any error text. Mark what is missing rather than guessing.

### 2. Search for an existing issue

Search the tracker for the error string and the feature name. If a match exists, add your evidence to it instead of filing a duplicate.

### 3. Write a one-line summary that names the symptom and the trigger

Pattern: `<what goes wrong> when <condition>`. "Agent deployment fails silently and agent disappears from list after workflow completes" — not "Deployment broken" or "URGENT bug!!".

### 4. Write minimal, numbered reproduction steps

Start from a known state (logged-in user, fresh project, specific data). One action per step. Remove steps that don't affect the outcome. State the reproduction rate ("3 of 3 attempts", "intermittent, about 1 in 5").

### 5. State expected and actual behavior separately

Expected: what should happen and why you believe so (docs, previous version, spec). Actual: what you observed — not your theory of the cause.

### 6. Attach evidence verbatim

Paste error messages, codes, and log excerpts in code blocks exactly as shown. Add screenshots or a short recording for visual bugs, with a one-line caption. Include request IDs, timestamps, and correlation IDs when available.

### 7. Redact sensitive data

Replace tokens, passwords, customer names, emails, and internal IDs with placeholders like `[USER_ID]` or `[PROJECT_NAME]`. Never paste credentials, even expired ones.

### 8. Rate impact from evidence

| Severity | Meaning |
|----------|---------|
| Critical | Service down, data loss, or security exposure |
| High | Major feature broken, no workaround |
| Medium | Feature impaired, workaround exists |
| Low | Cosmetic or minor inconvenience |

Add one sentence on who is affected and whether it is a regression ("worked yesterday", "worked in v2.3").

### 9. Add context last, labeled as hypothesis

Recent changes, suspected cause, or related issues go in "Additional context", clearly marked as guesses.

## Rules

- One bug per report; split compound reports.
- Facts in the main fields, hypotheses only in "Additional context".
- Error text is pasted, never paraphrased or retyped.
- Every report states the environment and the reproduction rate.
- Severity reflects impact, not urgency of the reporter's feelings.
- Placeholder anything sensitive before posting.

## Examples

**From voice dictation:** "so I tried to deploy the agent and it just failed silently no error the workflow ran but then poof gone from the list had to refresh and try again three times" becomes:

```markdown
## Summary
Agent deployment fails silently — agent disappears from list, no error shown

## Environment
- Product: [PRODUCT], region westus2

## Reproduction steps (3 of 3 attempts before success)
1. Open agent deployment and configure an agent
2. Deploy; observe the workflow completes
3. Return to the agent list

## Expected
Agent appears with deployment status; failures show an error

## Actual
Agent is missing from the list; no error; page refresh and redeploy needed

## Impact
High — blocks deployment and gives no failure cause
```

**From an error paste:** "403 PERMISSION_DENIED publishing to Teams, worked yesterday" → summary "403 PERMISSION_DENIED when publishing agent to Teams channel", error block verbatim, impact High with "regression since [DATE]" noted.

## Common Mistakes

- **Vague summary** — "Login doesn't work" hides which login, which error, and which users.
- **Diagnosis instead of observation** — "The cache is broken" sends the fixer to the cache; report the symptom.
- **Missing version and environment** — the most common reason for "cannot reproduce."
- **Screenshot of text** — paste the text so it is searchable and copyable; screenshots are for visual issues.
- **Steps that skip the starting state** — "Click Save" fails if the reader doesn't know which page or data.
- **Inflated severity** — calling everything Critical teaches triage to ignore the label.

## When NOT to Use

- Security vulnerabilities — follow the project's private disclosure process instead of a public issue.
- Feature requests or design proposals — use a user story or proposal format.
- Triaging a report someone else filed — use `triage-bug-report`.
