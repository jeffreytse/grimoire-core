---
name: triage-feature-requests
description: Use when a pile of customer feature requests (from sales, support, community votes, or a feedback tool) has to turn into product decisions — the loudest customer or the highest vote count keeps setting the roadmap, requests describe solutions rather than problems, or the team cannot say which requests matter for the current product goal.
source: Teresa Torres, "Continuous Discovery Habits" (2021) — opportunities, not feature requests; Dan Olsen, "The Lean Product Playbook" (2015) — importance vs satisfaction; Anthony Ulwick, "What Customers Want" (2005) — outcome-driven innovation; Marty Cagan, "Inspired" (2nd ed., 2017); phuryn/pm-skills analyze-feature-requests and prioritize-features (MIT)
tags: [feature-requests, customer-feedback, product-prioritization, backlog-triage, opportunity-mapping, product-discovery]
related: [design-voice-of-customer-program, apply-jobs-to-be-done, apply-kano-model, write-research-synthesis, write-user-story]
---

# Triage Feature Requests

Turn requested solutions into the underlying problems, cluster them into themes, weigh each theme by who has it and how well it fits the current product goal, and decide — build, investigate, or decline — with alternatives considered for every theme you pursue.

## Why This Is Best Practice

**Adopted by:** Torres' continuous-discovery practice reframes requests as opportunities on an opportunity solution tree; Olsen's importance-versus-satisfaction analysis and Ulwick's outcome-driven innovation both prioritize underserved customer needs rather than requested features; Cagan warns that customers are not the source of solutions.
**Impact:** Clustering by problem reveals that many differently worded requests share one root need, so one solution serves several; it also stops a single large account from steering the roadmap.
**Why best:** Counting votes overweights vocal and existing users, ignores who is *not* asking (churned users, prospects), and commits to the first proposed solution. Problem-first triage keeps the decision tied to strategy and leaves the solution open.

Sources: Torres, *Continuous Discovery Habits* (2021); Olsen, *The Lean Product Playbook* (2015); Ulwick, *What Customers Want* (2005); Cagan, *Inspired* (2017)

## Steps

### 1. Restate the current product goal

Write the outcome the team is accountable for this cycle (e.g., "raise week-4 retention of new teams"). Triage is relative to that goal; without it, every request looks equally urgent.

### 2. Normalize every request

For each request record: verbatim text, who asked (segment, plan, revenue, new vs. long-time), source channel, date. Keep the verbatim — paraphrase loses meaning.

### 3. Ask "why" to find the problem

Rewrite each request as the problem behind it: "Add Excel export" → "I need to share these numbers with my finance team, who don't have accounts." If the record does not reveal the problem, mark it for a follow-up question rather than guessing.

### 4. Cluster by problem, not by feature

Group restated problems into themes. Name each theme from the customer's perspective ("I can't get data to people outside the tool"). Count distinct customers per theme, not raw requests.

### 5. Weigh each theme

| Factor | Question |
|--------|----------|
| Goal fit | Does solving it move the current product goal? |
| Reach | How many customers / which segments have it, including non-requesters? |
| Severity | How bad is it today (workaround cost, churn reason, deal blocker)? |
| Satisfaction gap | Important *and* poorly served today? |
| Effort and risk | Rough size and uncertainty (refine later) |

Watch for bias: one enterprise account, one vocal community member, or sales urgency can inflate a theme.

### 6. Generate alternatives for promising themes

For each theme you will pursue, list at least three possible solutions, including the requested one, a smaller one, and a non-feature one (docs, onboarding, integration). Note the riskiest assumption of each.

### 7. Decide and close the loop

Mark each theme **build next**, **investigate** (needs discovery), **later**, or **won't do** (with reason). Tell requesters what happened to their request and why — even a "no" builds trust.

## Rules

- Prioritize problems; treat the requested feature as one candidate solution.
- Count customers and segments, not votes or tickets.
- Always judge against the current goal and strategy.
- Keep verbatims and requester metadata linked to every theme.
- Close the loop with requesters.

## Examples

**Clustering:** 40 requests — "CSV export," "PDF reports," "share link for non-users," "email weekly summary" — collapse into one theme: "I need to show results to people who don't log in." 23 distinct accounts, mostly team leads at renewal time. The team tests a read-only share link first (smallest solution); PDF is deferred.

**Bias caught:** "SSO" has the most votes, but all from one enterprise prospect's 15 employees. Reach is one account; it goes to sales-led evaluation, not the core roadmap.

## Common Mistakes

- **Ranking by vote count** or by the most recent escalation.
- **Building the request literally** when a cheaper solution solves the problem.
- **Losing the requester link**, so no one can be followed up.
- **Ignoring silent segments** — churned users and prospects rarely file requests.
- **Triage without a goal**, producing a generic top-10 list.

## When NOT to Use

- Setting up the ongoing feedback pipeline and two-way communication — use `design-voice-of-customer-program`.
- Scoring an already well-defined set of initiatives — use a prioritization framework such as RICE or `apply-kano-model`.
- Individual bug reports — use `triage-bug-report`.
