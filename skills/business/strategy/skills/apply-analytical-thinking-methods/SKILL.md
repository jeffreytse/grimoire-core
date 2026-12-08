---
name: apply-analytical-thinking-methods
description: Use when facing a business or data question — why a metric moved, where to focus, what drives what, how something is trending — and you're unsure how to approach it, so analysis turns into a pile of charts instead of choosing the method (classification, matrix, funnel, correlation, attribution, logic, time series, feedback loop, comparison) that fits the question.
source: Stephen Few, "Show Me the Numbers" (2004; 2nd ed. 2012) — quantitative relationship types; John Tukey, "Exploratory Data Analysis" (1977); Barbara Minto, "The Pyramid Principle" (1987); Donella Meadows, "Thinking in Systems" (2008)
tags: [analytical-thinking, data-analysis, problem-analysis, analysis-methods, business-analytics, structured-thinking]
related: [design-issue-tree, apply-mece, audit-marketing-funnel, diagnose-ecommerce-sales-decline, review-argument-soundness, apply-systems-thinking-analysis, write-business-performance-analysis]
---

# Apply Analytical Thinking Methods

Match the question to one of nine analytical methods — classification, matrix, funnel, correlation, attribution, logic, time series, feedback loop, comparison — then combine two or three to reach an answer.

## Why This Is Best Practice

**Adopted by:** These methods are the standard toolkit of business and data analysts: Few's "Show Me the Numbers," widely used in analytics and business-intelligence training, defines the core quantitative relationships (part-to-whole, ranking, time series, deviation, distribution, correlation, nominal comparison). Funnels, driver trees, 2×2 matrices and feedback loops are standard at consulting firms and in product analytics tools (Google Analytics, Amplitude, Tableau).
**Impact:** Tukey's exploratory data analysis established that the right view of data reveals patterns that summary statistics hide; Few showed that each analytical question corresponds to a specific relationship type and display, so choosing the method first leads to faster, clearer answers. Using a deliberate method also reduces cherry-picking of whichever chart supports a prior view.
**Why best:** The alternative — opening a dashboard and looking for "insights" — produces activity without answers. Starting from the question and selecting the matching method (or combination) focuses data collection and makes the reasoning easy for others to follow.

Sources: Few, "Show Me the Numbers: Designing Tables and Graphs to Enlighten" (2nd ed., 2012); Tukey, "Exploratory Data Analysis" (1977); Minto, "The Pyramid Principle" (1987); Meadows, "Thinking in Systems" (2008)

## Steps

### 1. Write the question

One specific question: "Why did repeat purchases fall in Q3?" or "Which customer segment should we prioritize?" The question chooses the method.

### 2. Choose the method(s)

| Method | Use when the question is about… | Typical view | Skill |
|--------|----------------------------------|--------------|-------|
| Classification | What it's made of; categories and shares | Pie/stacked bar, breakdown table | `apply-mece` |
| Matrix | Positioning items on two dimensions to prioritize | 2×2 quadrant (e.g., impact × effort) | `apply-eisenhower-matrix` |
| Conversion (funnel) | Where people drop out along a path | Funnel by step | `audit-marketing-funnel` |
| Correlation | Whether two variables move together | Scatter plot, correlation coefficient | `apply-illusory-correlation-correction` |
| Attribution | Which factors explain an outcome | Driver tree, factor decomposition | `design-issue-tree` |
| Logic | Whether a conclusion follows (induction, deduction) | Argument chain | `review-argument-soundness` |
| Time series | Trends, seasonality, cycles over time | Line chart, year-over-year | `write-business-performance-analysis` |
| Feedback loop | How parts reinforce or balance each other | Causal loop diagram | `apply-systems-thinking-analysis` |
| Comparison | How items differ — across peers (horizontal) or over time (vertical), YoY and MoM | Bar chart, variance table | `write-business-performance-analysis` |

### 3. Combine methods into an analysis path

Most questions need a sequence. Example for a metric drop: time series (when did it start?) → comparison (vs last year, vs peers) → attribution (which factor moved?) → classification (which segment?) → funnel (which step?) → correlation (what changed alongside?) → logic check of the conclusion.

### 4. Gather the right data

For each method, list the data needed, its source and time range. Check definitions and data quality before analysis.

### 5. Analyze and state findings as "so what"

For each step, write one sentence: what the data shows and what it means for the question. Distinguish correlation from causation; confirm causes with experiments where possible.

### 6. Synthesize the answer

Combine findings into a conclusion with supporting points (`apply-pyramid-principle`) and the action it implies.

## Rules

- Start from a specific question, not from available data.
- Pick the method that matches the question type.
- Combine methods; one view rarely answers a real question.
- Compare against a baseline (time, peers, target) before judging.
- Never treat correlation as causation without further evidence.
- End every analysis with a "so what" and an action.

## Examples

**"Why did repeat purchases fall in Q3?"** Time series: decline began in July. Comparison: down 12% YoY, while peers are flat. Attribution: repeat rate = second-order rate × order frequency; the second-order rate fell. Classification: decline concentrated in customers acquired through a July discount campaign. Funnel: these customers rarely open post-purchase emails. Correlation: customers who used the discount code have half the repeat rate. Conclusion: the discount attracted low-intent buyers; adjust targeting and post-purchase onboarding.

## Common Mistakes

- **Chart tourism:** browsing dashboards without a question.
- **One-method analysis:** a trend line with no breakdown or comparison.
- **No baseline:** numbers judged without comparing to anything.
- **Correlation as cause:** acting on coincidences.
- **Findings without "so what":** charts nobody can act on.

## When NOT to Use

- Formal statistical inference or modeling — use proper statistical methods and a data scientist.
- Problems that are purely qualitative or values-based.
- Decisions that need an experiment rather than analysis — run an A/B test (`run-ab-test`).
