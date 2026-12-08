---
name: apply-calibrated-forecasting
description: Use when making predictions that guide decisions — project outcomes, market moves, hiring results, whether a plan will work — and you want to know whether your judgment is actually reliable, by stating specific probabilities, recording them, and scoring yourself when the results arrive.
source: Philip Tetlock & Dan Gardner, "Superforecasting — The Art and Science of Prediction" (2015); Good Judgment Project (IARPA Aggregative Contingent Estimation tournament, 2011–2015); Glenn Brier (1950), Monthly Weather Review — Brier score
tags: [forecasting, calibration, probabilistic-thinking, prediction-tracking, decision-journal, brier-score]
related: [apply-reference-class-forecasting, apply-falsifiability-test, apply-critical-thinking-review, apply-hindsight-bias-correction, apply-statistical-prediction-preference]
---

# Apply Calibrated Forecasting

Turn judgments into specific, dated probability forecasts, update them in steps as evidence arrives, record them, and score them against outcomes so your accuracy becomes visible and improvable.

## Why This Is Best Practice

**Adopted by:** Calibrated probability forecasting is standard in weather services (where forecasts are scored, e.g., with the Brier score) and was validated for geopolitical forecasting in IARPA's ACE tournament, which the Good Judgment Project won. Its methods are now used by Good Judgment Inc. clients, forecasting platforms (Metaculus), intelligence analysis training, and investment and policy teams. Tetlock's "Superforecasting" codified the practices.
**Impact:** In the IARPA tournament, the Good Judgment Project's forecasters outperformed the other research teams, and Tetlock reports that its best forecasters beat a prediction market of intelligence analysts with access to classified information by roughly 25–30%. Earlier, Tetlock's "Expert Political Judgment" (2005) found that many experts' unrecorded, unscored predictions performed little better than chance — showing that accuracy is rarely known until it is measured.
**Why best:** The alternatives — vague predictions ("likely," "could happen") and memory of past calls — can't be scored and are distorted by hindsight bias. Numeric, dated forecasts with review create a feedback loop: you learn whether your 70% calls happen about 70% of the time, and adjust.

Sources: Tetlock & Gardner, "Superforecasting" (2015); Tetlock, "Expert Political Judgment" (2005); Mellers et al., "Psychological Strategies for Winning a Geopolitical Forecasting Tournament," Psychological Science 25 (2014); Brier, "Verification of forecasts expressed in terms of probability," Monthly Weather Review 78 (1950)

## Steps

### 1. Write a resolvable question

Specific outcome, measure and deadline that a neutral person could judge: "Will the new pricing page lift paid conversions above 3.0% for June?" — not "Will the pricing change work?"

### 2. Start from the base rate

How often do similar things happen? Use `apply-reference-class-forecasting` for the outside view, then adjust for this case's specifics (inside view).

### 3. Give a probability, not a word

State a number (e.g., 65%). Avoid 0% and 100% unless certain. Break complex questions into parts and combine them.

### 4. Record it

Log date, question, probability, key reasons, and what would change your mind — in a decision journal or spreadsheet. Unrecorded forecasts get rewritten by memory.

### 5. Update in small steps

As new evidence arrives, adjust the number — usually by modest amounts, not swings from 20% to 90%. Log each update with its reason.

### 6. Score when the question resolves

Use the Brier score: (forecast − outcome)², where outcome is 1 or 0; lower is better (0 = perfect; always saying 50% scores 0.25). Over many forecasts, check calibration: of all the things you said were 70% likely, did about 70% happen?

### 7. Review and adjust

Every quarter, review: Where were you overconfident or underconfident? Which reasons proved right? Adjust your habits (e.g., more base-rate weight, less extreme numbers).

## Rules

- Questions must be specific, measurable and dated.
- Start from the base rate.
- Use numbers, not vague words.
- Write every forecast down before the outcome.
- Update incrementally with new evidence.
- Score forecasts and review calibration regularly.

## Examples

**Product manager's launch forecasts:** Over a year, the PM records 40 forecasts ("Feature X adopted by >20% of active users in 30 days: 70%"). Scoring shows their 80–90% forecasts came true only 60% of the time — overconfident. They start anchoring on the team's historical adoption rates; next year's Brier score improves from 0.24 to 0.17.

## Common Mistakes

- **Vague questions:** "Will it go well?" can't be scored.
- **Words instead of numbers:** "likely" means 55% to one person and 85% to another.
- **No record:** memory credits you with the right calls (hindsight bias).
- **Overreacting to news:** big jumps on each headline.
- **Judging single outcomes:** a 70% forecast that didn't happen isn't necessarily wrong; judge over many.

## When NOT to Use

- One-off unique events where no feedback will ever arrive — still useful for clarity, but calibration can't be learned.
- Decisions where a simple statistical model outperforms judgment — use the model (`apply-statistical-prediction-preference`).
- Trivial predictions not worth tracking.

> For mental health concerns, consult a qualified mental health professional.
