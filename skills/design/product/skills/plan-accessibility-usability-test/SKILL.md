---
name: plan-accessibility-usability-test
description: Use when a product has passed automated or expert accessibility checks but has never been used by people with disabilities — or when a team wants to know whether screen reader, keyboard, magnification, voice-control, or cognitive-accessibility users can actually complete key tasks, not just whether the code conforms to WCAG.
source: W3C Web Accessibility Initiative, "Involving Users in Evaluating Web Accessibility" and "Involving Users in Web Projects for Better, Easier Accessibility"; Shawn Lawton Henry, "Just Ask — Integrating Accessibility Throughout Design" (2007); W3C, "Web Content Accessibility Guidelines (WCAG) 2.2" (2023); Section 508 / GSA usability testing with people with disabilities guidance; owl-listener/designer-skills accessibility-test-plan (MIT)
tags: [accessibility-testing, usability-testing, assistive-technology, inclusive-research, screen-reader, wcag]
related: [audit-accessibility, run-usability-testing, design-accessibility-standards, apply-automated-accessibility-testing, apply-keyboard-accessibility, design-research-plan]
---

# Plan Accessibility Usability Test

Plan a usability study with participants who use assistive technologies or have disabilities: define the tasks, recruit across disability types and AT, prepare an accessible study setup, facilitate with adapted protocol, and report findings by user impact as well as WCAG criterion.

## Why This Is Best Practice

**Adopted by:** W3C WAI explicitly recommends involving people with disabilities in evaluation alongside conformance checks; government digital services (GOV.UK Service Standard, US Section 508 programs) require or recommend research with disabled users.
**Impact:** Automated tools detect only a portion of WCAG issues, and conformance does not guarantee usability — a page can pass every check yet be confusing to navigate by screen reader or exhausting by keyboard. Real users reveal those barriers and their severity.
**Why best:** Expert audits answer "does it conform?"; testing with disabled users answers "can people use it?" Doing both is the WAI-recommended combination.

Sources: W3C WAI user involvement guidance; Henry (2007); WCAG 2.2; Section508.gov

## Steps

### 1. Fix obvious conformance issues first

Run an expert/automated audit and fix blockers before the study, so sessions surface usability problems rather than known bugs.

### 2. Define tasks and research questions

Pick the critical journeys (sign up, checkout, submit form, find information). Write realistic scenarios; the same tasks used in general usability testing work.

### 3. Plan the participant mix

Cover a range rather than one group: blind screen reader users, low-vision users (magnification, high contrast), keyboard-only or switch users, voice-control users, Deaf or hard-of-hearing users for media, and people with cognitive or learning disabilities. Within AT users, include different proficiency levels and common AT/browser pairings (e.g. JAWS or NVDA with Chrome/Firefox on Windows, VoiceOver with Safari on macOS/iOS, TalkBack on Android).

### 4. Recruit respectfully

Use disability organizations, specialist recruiters, and existing user panels. Pay fairly (often more, as sessions take longer). Ask about AT and needs in the screener; never ask for diagnosis.

### 5. Make the study itself accessible

Accessible consent forms and scheduling; remote sessions on the participant's own setup when possible (their configured AT is the realistic one); captioning or interpreters as needed; longer sessions with breaks.

### 6. Adapt facilitation

Let participants use their own AT settings; ask them to think aloud when practical but accept that screen reader users may need audio silence; don't rescue too early; record screen and AT speech output.

### 7. Analyze and report

For each issue: task, participant AT, what happened, severity (blocker / major / minor), related WCAG success criterion if any, and recommended fix. Note issues that are usability problems with no WCAG criterion — they still matter.

## Rules

- Test on participants' own assistive tech when possible.
- Recruit across disability types; one screen reader user is not "accessibility tested."
- Never use simulations (sighted people with screen readers) as a substitute for users.
- Report severity by user impact, not just conformance.
- Compensate fairly and make every study artifact accessible.

## Examples

**Conformant but unusable:** A checkout passed WCAG audit, but screen reader participants took several minutes to find the error after submit because focus stayed on the button. Moving focus to an error summary fixed it — an issue no automated tool flagged.

**Cognitive load:** Participants with dyslexia abandoned a dense terms page; adding a plain-language summary and headings improved completion.

## Common Mistakes

- **Only testing with screen reader users**, ignoring motor, low vision, and cognitive needs.
- **Testing before fixing basic audit blockers.**
- **Forcing a lab machine** with unfamiliar AT settings.
- **Treating a WCAG pass as done.**
- **Inaccessible recruitment and consent forms.**

## When NOT to Use

- You need a conformance report — use `audit-accessibility`.
- Adding automated checks to CI — use `apply-automated-accessibility-testing`.
