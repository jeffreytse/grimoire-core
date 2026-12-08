---
name: design-growth-loop
description: Use when user growth depends on ever-rising ad spend or one-off pushes and stalls when they stop — and the team needs a growth engine where each cohort of users brings in the next, instead of a linear acquisition funnel.
source: Brian Balfour, Casey Winters, Kevin Kwok & Andrew Chen, "Growth Loops are the New Funnels" (Reforge); Andrew Chen, "The Cold Start Problem" (2021)
tags: [growth-loop, sustainable-growth, viral-loop, user-acquisition, growth-engine, product-led-growth]
related: [design-referral-program, run-growth-experiment, calculate-cac-ltv, audit-marketing-funnel, design-feedback-loops]
---

# Design Growth Loop

Model growth as a closed loop where the output of one user cohort becomes the input that acquires the next, then strengthen the weakest step.

## Why This Is Best Practice

**Adopted by:** Growth loops are the core model taught by Reforge, whose programs are used by growth teams across major tech companies, and are described in Andrew Chen's "The Cold Start Problem" (Chen led growth at Uber). Well-known products run on explicit loops — Dropbox's referral loop, Pinterest's and YouTube's user-generated content loops, Slack's and Zoom's invite loops — and Amplitude's product guidance teaches the same model.
**Impact:** In a loop, growth compounds: each new cohort produces inputs (invites, content, revenue) that acquire more users, so growth continues when one-time spend stops. In a pure funnel, acquisition stops the moment spend stops. Loop thinking also exposes which single step (e.g., invite acceptance rate) limits growth, focusing work where it multiplies.
**Why best:** The AARRR funnel treats acquisition, activation and referral as separate stages owned by separate teams, hiding how they feed each other. A loop shows the whole cycle and its cycle time, so the team can pick the loop that fits the product and fix the bottleneck instead of buying more top-of-funnel traffic.

Sources: Balfour, Winters, Kwok & Chen, "Growth Loops are the New Funnels" (Reforge blog); Chen, "The Cold Start Problem" (Harper Business, 2021)

## Steps

### 1. Pick the loop that matches how the product creates value

| Loop | Input → action → output that feeds new input | Fits |
|------|----------------------------------------------|------|
| Viral / invite | User signs up → invites colleagues to collaborate → invitees sign up | Collaboration, communication, marketplaces |
| User-generated content | User creates content → content indexed by search/shared → visitors sign up | Q&A, reviews, design, video |
| Paid | Revenue from users → reinvested in ads → new paying users | Products where LTV comfortably exceeds CAC |
| Sales | Revenue → hire sales reps → close new accounts | High-value B2B |
| Company content | Team publishes → search/social traffic → signups | Products with a clear expert audience |

Choose one primary loop. Most products run one dominant loop plus one or two minor ones.

### 2. Draw the loop step by step

Write each step with its conversion rate: e.g., new user → creates a shareable board (40%) → shares it (25%) → each share gets 8 views → 3% of viewers sign up. Multiply through to get new users generated per new user.

### 3. Measure cycle time

Time from a user joining to the users they bring joining. Shorter cycles compound faster — halving cycle time often matters more than a small conversion gain.

### 4. Find the weakest step

Compare each step's rate with benchmarks and with what users actually do. The step with the largest gap is the bottleneck. Interview users at that step.

### 5. Run experiments on the bottleneck only

Use `run-growth-experiment` on that one step (e.g., make sharing the default output, improve the landing page invitees see). Re-multiply the loop after each win.

### 6. Track loop output as the north-star growth metric

Report new users (or revenue) produced by the loop per cohort, alongside paid acquisition, so the team sees whether the engine is getting stronger or relying on spend.

## Rules

- Pick one primary loop that matches the product's value, not the loop a competitor uses.
- Write every step with a measured rate; unmeasured steps are guesses.
- Work on the weakest step first.
- Watch cycle time as closely as conversion.
- A paid loop works only while LTV exceeds CAC with margin (`calculate-cac-ltv`).

## Examples

**Design tool:** Loop: designer creates file → shares link for feedback → reviewers view without account → 4% of reviewers sign up. Bottleneck: only 18% of new users ever share. Experiment: prompt to share for feedback when the first design is finished. Sharing rises to 27%; new users per cohort rise by half with no added spend.

## Common Mistakes

- **Copying a loop that doesn't fit:** forcing invites into a solo-use product produces spam, not growth.
- **Optimizing every step at once:** effort spreads thin; the bottleneck stays.
- **Ignoring cycle time:** a strong loop that takes six months to turn barely compounds.
- **Counting signups, not activated users:** loops fed by low-quality signups don't sustain.
- **Abandoning the funnel view entirely:** activation and retention still determine how much each loop turn produces.

## When NOT to Use

- Before users get real value — no loop amplifies a product people don't keep using.
- One-off, low-frequency purchases with no sharing or content output.
- Enterprise deals driven by long procurement cycles — use account-based marketing and sales planning instead.
