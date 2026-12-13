---
name: calculate-decision-expected-value
description: Use when choosing among risky options — a launch, a bet on a hire, a pricing change, an investment of time — where outcomes are uncertain and people argue from "it will work" or "it might fail", and you need to weigh each option by probability, payoff size, and downside cost.
source: Pierre-Simon Laplace and Blaise Pascal, expected value theory; John von Neumann & Oskar Morgenstern, "Theory of Games and Economic Behavior" (1944); Annie Duke, "Thinking in Bets" (2018); Daniel Kahneman & Amos Tversky, "Prospect Theory," Econometrica (1979)
tags: [expected-value, probabilistic-thinking, decision-analysis, risk, bets, uncertainty]
related: [apply-calibrated-forecasting, apply-bayesian-reasoning, apply-opportunity-cost-analysis, apply-antifragile-design, review-outcome-attribution]
---

# Calculate Decision Expected Value

For each option, list the main outcomes, estimate their probabilities and payoffs, compute the probability-weighted value, check the worst case is survivable, and repeatedly choose positive-expected-value options you can afford to lose on.

## Why This Is Best Practice

**Adopted by:** Expected value is the basis of decision analysis (von Neumann & Morgenstern), used in finance, insurance, venture capital, poker, and drug development portfolio decisions. Duke's *Thinking in Bets* brought it to business decision-making. Kahneman & Tversky's prospect theory documents why intuition deviates from it.
**Impact:** Prospect theory shows people overweight small probabilities, weigh losses about twice as heavily as gains, and judge by vivid scenarios — leading to inconsistent risk choices. Explicit estimates make assumptions debatable and enable learning when outcomes come in. Venture portfolios succeed by making many positive-EV bets where a few large wins cover many losses.
**Why best:** The alternatives — deciding by the most likely outcome, or by fear of the worst — ignore either upside size or probability. Expected value combines both; adding a survivability check guards against ruin.

Sources: von Neumann & Morgenstern (1944); Kahneman & Tversky, *Econometrica* 47(2) (1979); Duke, *Thinking in Bets* (2018)

## Steps

### 1. Define the options

Include "do nothing" and the realistic alternatives.

### 2. List main outcomes for each

Three to five outcomes is enough: strong success, moderate, failure, disaster.

### 3. Estimate probabilities

Use base rates from similar cases, then adjust (`apply-calibrated-forecasting`). Probabilities must sum to 100%.

### 4. Estimate payoffs, including costs

Value of each outcome in money or another common unit, net of cost.

### 5. Compute expected value

| Outcome | Probability | Payoff | Weighted |
|---------|-------------|--------|----------|
| Big win | 20% | +$500k | +$100k |
| Modest | 40% | +$50k | +$20k |
| Fail | 40% | −$100k | −$40k |
| **EV** | | | **+$80k** |

### 6. Check survivability and decide

If the worst outcome would be ruinous, reject or reduce the bet size — even with positive EV. Otherwise choose the highest-EV option and record your estimates to review later (`review-outcome-attribution`).

## Rules

- Consider probability, payoff size, and downside together.
- Use base rates before personal judgment.
- Never accept a risk of ruin for expected value.
- Write estimates down before outcomes are known.
- Judge decisions over many bets, not single outcomes.

## Examples

**Conference sponsorship:** $40k cost. Estimates: 25% chance of a $300k deal, 50% chance of $40k in smaller deals, 25% nothing. EV = $75k + $20k − $40k = +$55k. Worst case −$40k is affordable. Sponsor.

**Betting the company on one client:** Positive EV, but failure (30%) would bankrupt the firm. Reduce exposure: take a smaller pilot.

## Common Mistakes

- **Most-likely-only thinking:** ignoring tail payoffs.
- **Ignoring ruin:** high EV, fatal downside.
- **False precision:** debating decimal points.
- **Overconfident probabilities:** no base rates.
- **Judging by one outcome:** a good bet can lose.

## When NOT to Use

- Decisions dominated by values or ethics.
- Situations with unknowable probabilities and catastrophic tails — use `apply-antifragile-design`.
- Trivial choices.
