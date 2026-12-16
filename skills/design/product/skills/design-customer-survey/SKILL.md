---
name: design-customer-survey
description: Use when someone is about to send a customer or market survey — or has drafted one — and needs to know whether a survey can answer the question at all, who to sample, and how to word and test questions so the results are not biased or unusable.
source: Don Dillman, Jolene Smyth & Leah Christian, "Internet, Phone, Mail, and Mixed-Mode Surveys — The Tailored Design Method" (4th ed., Wiley, 2014); Pew Research Center, "Questionnaire Design" methods guide; AAPOR, "Best Practices for Survey Research"; Rob Fitzpatrick, "The Mom Test" (2013); deanpeters/Product-Manager-Skills survey-design-advisor (CC BY-NC-SA 4.0)
tags: [survey-design, questionnaire, sampling, response-bias, user-research, product-manager, quantitative-research]
related: [design-research-plan, run-user-interview, write-research-synthesis, run-product-analytics-investigation, apply-product-market-fit-test]
---

# Design a Customer Survey

Decide first whether a survey fits the question, then define the decision, the population and sample, and the shortest set of neutral, behavior-anchored questions — and pretest before sending.

## Why This Is Best Practice

**Adopted by:** Dillman's Tailored Design Method is the standard reference for self-administered survey design; Pew Research Center and AAPOR publish the questionnaire and sampling guidance used across professional survey research. UX research teams (e.g. Nielsen Norman Group) apply the same principles to product surveys.
**Impact:** Most survey failures are built in before sending — leading wording, wrong sample, too long, or asking people to predict their own future behavior. These errors cannot be fixed by analysis afterward.
**Why best:** Surveys are good at measuring how common something is among a defined population; they are poor at discovering why or predicting what people will do. Matching the method to the question avoids confidently wrong numbers.

Sources: Dillman et al., *Tailored Design Method* (2014); Pew Research Center methods; AAPOR best practices; Fitzpatrick, *The Mom Test* (2013)

## Steps

### 1. Write the decision and the question

"We'll decide whether to build team billing. We need to know what share of accounts pay for multiple seats on separate cards." If you cannot name the decision, do not send a survey.

### 2. Check that a survey fits

| Question type | Best method |
|---------------|-------------|
| How common / how often / which of these | Survey ✓ |
| Why something happens, unknown problems | Interviews first; survey later to size what you found |
| What people will do or pay | Behavioral test (fake door, pre-order, pricing experiment); stated intent is unreliable |
| What people actually do in the product | Usage analytics |

### 3. Define population and sample

Name who must answer (role, segment, behavior) and how you will reach them. Watch for coverage gaps (customers you cannot email), self-selection, and non-response (who ignores the survey). Use screening questions; report the sample's makeup with results. For estimates of proportions, size the sample for the precision the decision needs rather than a round number.

### 4. Write the fewest questions that answer the decision

- Every question maps to the decision; cut the rest.
- Ask about specific past behavior ("In the last 30 days, how many times…") over attitudes or predictions.
- Neutral wording; no leading or loaded terms; one idea per question (no double-barrelled items).
- Balanced scales with labeled points; include "don't know" / "not applicable" when real.
- Mutually exclusive, exhaustive options; add "other (specify)".
- Put sensitive and demographic questions near the end; watch order effects from earlier questions.
- Keep it short — completion and attention drop as length grows.

### 5. Pretest

Run cognitive interviews with three to five target respondents ("tell me what this question means to you"), then a small soft launch. Fix confusing items and check timing and logic before full send.

### 6. Plan analysis before sending

Specify the cuts you will make (segments), how you will treat partial responses, and how open-ended answers will be coded.

### 7. Report honestly

Report sample size, response rate, who is missing, and margin of uncertainty; separate what respondents said from what you infer.

## Rules

- No survey without a named decision.
- Surveys measure prevalence; they do not discover causes or predict behavior.
- Past behavior over hypothetical intent.
- Every question earns its place.
- Pretest every survey.

## Examples

**Feature-demand survey rewrite:** Draft asks "Would you use team billing?" (hypothetical, leading). Rewritten: "How does your company pay for your seats today?" with exhaustive options, sent to a random sample of multi-seat accounts. Result sizes the problem; a fake-door test then measures intent.

**Churn survey:** Team wants reasons for cancellation. Five exit interviews first surface the reason categories; the cancellation survey then uses those as options to size each reason.

## Common Mistakes

- **Asking people to predict** purchase or usage.
- **Leading and double-barrelled questions.**
- **Surveying whoever is easiest to reach** and generalizing to everyone.
- **Long surveys** "since we're asking anyway."
- **Skipping the pretest.**

## When NOT to Use

- Discovering unknown problems — use `run-user-interview`.
- Measuring actual behavior — use `run-product-analytics-investigation`.
- Testing willingness to pay — use a behavioral experiment.
- Product-market-fit benchmarking — use `apply-product-market-fit-test`.
