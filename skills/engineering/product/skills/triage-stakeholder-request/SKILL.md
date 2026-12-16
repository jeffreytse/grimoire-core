---
name: triage-stakeholder-request
description: Use when a product manager receives a loaded request — an executive Slack ping, a sales escalation, a customer email demanding a feature, a mandate from leadership — and needs to work out what is really being asked, what problem sits behind it, and how to respond before committing or pushing back.
source: Clayton Christensen et al., "Competing Against Luck" (2016) — jobs to be done; Marty Cagan, "Inspired" (2nd ed., 2017) — stakeholder management and problem-over-solution; Roger Fisher & William Ury, "Getting to Yes" (1981) — interests behind positions; IIBA, "BABOK Guide" v3 (2015) — elicitation and requirements classification; deanpeters/Product-Manager-Skills incoming-request-advisor (CC BY-NC-SA 4.0)
tags: [stakeholder-management, feature-requests, requirements-elicitation, product-manager, jobs-to-be-done, interests-not-positions]
related: [apply-jobs-to-be-done, apply-problem-reframing, write-problem-statement, apply-power-mapping, apply-opportunity-solution-tree]
---

# Triage a Stakeholder Request

Break an incoming request into the literal ask, the underlying job behind it, the sender's position and stake, must-haves versus nice-to-haves, constraints, and open questions — then reply with a clarifying conversation rather than an immediate yes or no.

## Why This Is Best Practice

**Adopted by:** Separating the stated request from the underlying need is a core principle of requirements engineering, of Cagan's product management practice ("stakeholders bring solutions; our job is to find the problem"), of jobs-to-be-done, and of principled negotiation (interests behind positions, Fisher & Ury).
**Impact:** Requests taken literally produce features that satisfy the wording but not the need, and erode trust when they miss. Requests refused without understanding create escalations. Decoding first lets the PM find a cheaper or better route to the real goal.
**Why best:** A quick structured read is proportionate — it takes minutes, keeps the relationship intact, and turns a demand into a shared problem.

Sources: Christensen et al., *Competing Against Luck* (2016); Cagan, *Inspired* (2017); Fisher & Ury, *Getting to Yes* (1981)

## Steps

### 1. Capture the message verbatim

Paste the exact words, sender, channel, and any deadline. Size the depth of analysis to the message: a one-line ping needs a short read, a strategic mandate a full one.

### 2. Classify it

Feature request, bug/escalation, strategic mandate, information request, or customer commitment already made on your behalf. The class sets urgency and who else must be involved.

### 3. Read the sender

- **Power** — can they direct the work, or only influence it?
- **Stake** — what happens to them if this goes well or badly (a quota, a renewal, a board promise)?
- **Subtext** — urgency, frustration, or pressure implied but not stated.
Infer only from evidence in the message and known context; flag guesses as assumptions.

### 4. Separate the literal ask from the job

State the ask in one line, then the job behind it: "Add CSV export" → "finance needs to reconcile usage against invoices monthly." Ask "what would they do with it?" until you reach an outcome.

### 5. Sort requirements

- **Must-haves** — without these the request fails its purpose.
- **Nice-to-haves** — preferences.
- **Hard negatives** — what must not happen.
- **Success criteria** — how the sender will judge it done (these differ from must-haves).
- **Hard constraints** — dates, contracts, compliance.

### 6. List gaps and risks

What you do not know that would change the response, plus risks of saying yes (opportunity cost, precedent) or no (lost deal, escalation).

### 7. Reply to open a conversation

Draft a reply that acknowledges the request, plays back your understanding of the job, and asks the two or three questions that close the biggest gaps. Commit only to a next step and a date, not to the solution.

## Rules

- Never answer a loaded request before writing down the underlying job.
- Infer, don't invent — label assumptions.
- Distinguish success criteria from must-haves.
- Respond with understanding and questions first, decisions second.
- Keep the analysis proportionate to the message.

## Examples

**Sales escalation:** "Customer X will churn unless we add SSO by month end." Read: account executive with renewal at stake, no authority over roadmap. Job: the customer's security review requires centralized access control. Gap: is SAML required or would enforced MFA pass the review? Reply asks for the security questionnaire; it turns out MFA plus an audit log satisfies the requirement.

**Executive mandate:** "We need an AI feature this quarter." Job: the board wants a credible AI story. Must-have: something demonstrable to customers; nice-to-have: revenue impact. The PM proposes an assisted-search pilot tied to an existing pain rather than a generic chatbot.

## Common Mistakes

- **Literal execution** of the wording.
- **Reflexive no** without understanding the stake.
- **Projecting motives** without evidence.
- **Treating every preference as a must-have.**
- **Promising a solution in the first reply.**

## When NOT to Use

- Mapping all stakeholders of an initiative — use `apply-power-mapping`.
- Prioritizing many requests against each other — use a prioritization framework.
- Genuine incidents needing immediate action — handle the incident first.
