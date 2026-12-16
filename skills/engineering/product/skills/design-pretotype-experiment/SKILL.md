---
name: design-pretotype-experiment
description: Use when a team is about to build an MVP or feature to find out whether people want it — evidence so far is opinions, survey intent, or market reports about other products — and it needs a cheap test of real demand (fake door, landing page, pre-order, concierge, Wizard of Oz) with a falsifiable hypothesis and a pass/fail threshold set in advance.
source: Alberto Savoia, "The Right It" (2019) and "Pretotype It" (2011) — XYZ hypothesis, skin in the game, YODA; Eric Ries, "The Lean Startup" (2011) — concierge and Wizard-of-Oz MVPs; David J. Bland & Alexander Osterwalder, "Testing Business Ideas" (2019) — experiment library and evidence strength; Rob Fitzpatrick, "The Mom Test" (2013); phuryn/pm-skills brainstorm-experiments-new and brainstorm-experiments-existing (MIT)
tags: [pretotyping, demand-validation, fake-door-test, lean-experiments, product-discovery, hypothesis-testing]
related: [apply-lean-startup-methodology, design-experiment, run-customer-discovery, apply-product-market-fit-test, run-growth-experiment]
---

# Design Pretotype Experiment

Before building, state a falsifiable market hypothesis ("At least X% of Y will do Z"), shrink it to something testable this week, and run the cheapest experiment that makes people commit time, money, or reputation — judging the result against a threshold you wrote down before the data arrived.

## Why This Is Best Practice

**Adopted by:** Savoia developed pretotyping at Google as a way to test ideas before prototyping; Bland and Osterwalder's *Testing Business Ideas* catalogues the same experiment types (fake door, landing page, pre-sale, concierge, Wizard of Oz) used by Strategyzer clients; Lean Startup popularized concierge and Wizard-of-Oz MVPs.
**Impact:** Most new products fail because the market does not want them, not because they are badly built (Savoia's "Law of Failure"). A demand test that costs days can stop a build that would cost months.
**Why best:** Interviews and surveys measure stated intent, which overstates real behavior; market reports describe *other* people's products. Pretotypes collect *your own data* on *behavior with a cost*, which is the strongest early evidence available.

Sources: Savoia, *The Right It* (2019); Ries, *The Lean Startup* (2011); Bland & Osterwalder, *Testing Business Ideas* (2019); Fitzpatrick, *The Mom Test* (2013)

## Steps

### 1. Write the market engagement hypothesis

Form: **"At least X% of Y will Z."** X = a number you commit to; Y = a specific target market; Z = a concrete action with a cost. Example: "At least 10% of independent bookstore owners will pay $30/month for automated reorder suggestions."

### 2. Shrink it to a testable hypothesis ("hypozooming")

Narrow Y and Z to what you can reach now: "At least 10% of the 300 bookstore owners on our newsletter list who click the announcement will enter a card for a $30 pre-order." Keep X.

### 3. Pick the cheapest method with skin in the game

| Method | Tests | Skin in the game |
|--------|-------|------------------|
| Fake door / painted door | Will existing users try it? | Click, time |
| Landing page + sign-up | Will strangers want it? | Email (weak) |
| Pre-order / deposit | Will they pay? | Money (strong) |
| Concierge | Is the outcome valuable when delivered manually? | Time, repeat use |
| Wizard of Oz | Will they use an "automated" product run by humans? | Repeated behavior |
| Explainer video / ad | Does the message pull attention? | Clicks (weak) |

Prefer stronger commitment (money, repeat use) over weaker (likes, email).

### 4. Set threshold and stopping rule in advance

Write: metric, sample size or duration, pass threshold (X), and what you will do if it passes, fails, or lands in between. Decide this before launch.

### 5. Build the minimum and run it honestly

Build only what the method needs. For fake doors, show an honest "coming soon — want early access?" message after the click; refund deposits if you do not build. Avoid deceiving users in ways that harm trust or break consumer law.

### 6. Read the result against the threshold

Compare measured rate to X. Pass → next, more expensive test or build. Fail → pivot Y or Z, or kill. Near threshold → refine and retest, not "it's promising, let's build."

## Rules

- Hypothesis has numbers and a named market before any data.
- Your own data beats other people's data.
- Behavior with a cost beats stated intent.
- Thresholds and next actions are written before launch.
- Pretotypes must be honest and reversible for the people in them.

## Examples

**New product:** "At least 5% of visitors from a $500 targeted ad campaign aimed at freelance translators will pay a $10 refundable deposit for a glossary tool." Result: 1.2% deposit rate on 2,000 visitors. Below threshold — team changes Y to translation agencies before building anything.

**Existing product:** A "Schedule post" button (fake door) is added to 10% of users' composer. 4% click in two weeks against a 3% threshold; a follow-up concierge test (manual scheduling by support) confirms repeat use, so engineering starts.

## Common Mistakes

- **Vague hypothesis** ("people will like it") — any result looks like success.
- **Counting likes, survey "yes," or sign-ups** as proof of willingness to pay.
- **Moving the threshold** after seeing the data.
- **Over-building the pretotype** until it is an MVP.
- **Testing on friends or existing fans** instead of the target market.

## When NOT to Use

- Optimizing an existing, used feature with enough traffic — use `design-experiment` (A/B test).
- Demand is already proven and the question is usability — use usability testing.
- Regulated or safety-critical offers where a fake offer could cause harm or legal exposure.
