---
name: design-in-app-paywall
description: Use when designing or fixing the in-product moments that ask free or trial users to pay — feature-gate screens, usage-limit prompts, trial-expiry screens, upgrade modals, or mobile subscription paywalls — especially when upgrade rates are low, prompts appear before users have seen value, or users complain about nagging.
source: Apple App Store Review Guidelines §3.1.2 (auto-renewable subscriptions — clear terms before purchase); Google Play Developer Policy, Subscriptions; Wes Bush, "Product-Led Growth" (2019); Madhavan Ramanujam & Georg Tacke, "Monetizing Innovation" (2016); Nielsen Norman Group, research on modal dialogs and interruptions; coreyhaines31/marketingskills paywalls (MIT)
tags: [paywall, upgrade-prompts, freemium-conversion, product-led-growth, trial-conversion, monetization]
related: [design-pricing-strategy, design-onboarding-flow, prevent-dark-patterns, run-ab-test, design-subscription-cancellation-flow]
---

# Design In-App Paywall

Ask for payment at the moment a user hits the value they want more of, show concretely what upgrading unlocks for them, make the path to pay short, and always leave a respectful way back.

## Why This Is Best Practice

**Adopted by:** Product-led companies (as described in Bush's *Product-Led Growth*) convert free users through contextual upgrade moments rather than generic sales pushes; packaging research (Ramanujam & Tacke) ties conversion to gating the features specific segments value most. Apple and Google require subscription terms — price, period, renewal — to be clear before purchase.
**Impact:** Upgrade prompts timed to a value moment convert better and irritate less than random or first-session prompts; unclear subscription terms cause refunds, store rejections, and complaints.
**Why best:** "Value before ask" aligns the business moment with the user's motivation. Interrupting before value is felt trains users to dismiss prompts.

Sources: Apple App Store Review Guidelines §3.1.2; Google Play subscription policy; Bush, *Product-Led Growth* (2019); Ramanujam & Tacke, *Monetizing Innovation* (2016); Nielsen Norman Group; coreyhaines31/marketingskills paywalls (MIT)

## Steps

### 1. Map upgrade triggers to value moments

List where free users meet a limit: a gated feature they click, a usage cap they reach, a trial ending, a collaboration action (inviting a teammate). Rank by how strongly each signals the user already got value.

### 2. Choose the paywall type per trigger

- **Feature gate** — user tries a paid feature: show what it does for their current task, ideally with a preview of their own data.
- **Usage limit** — user hits a cap: show what they accomplished ("You've created 10 projects") and what upgrading allows.
- **Trial expiry** — summarize what they did during the trial and what they keep vs lose.
- **Mobile subscription paywall** — after onboarding shows the core experience, not before the user knows what the app does.

### 3. Build the screen

1. Headline about the outcome ("Unlock version history to restore any draft").
2. Concrete value demonstration — preview, before/after, or their own usage.
3. Short plan comparison with the current plan marked.
4. Clear price, billing period, renewal terms, and any trial terms.
5. One primary call to action describing the benefit.
6. A clearly visible "Not now" or "Continue with Free".

### 4. Shorten the path to pay

Pre-select the plan the trigger implies, keep the user in context (in-app checkout or native store purchase), and return them to the exact task after payment with the feature unlocked.

### 5. Set frequency and timing rules

Do not interrupt mid-task when a soft inline prompt will do; cap how often the same user sees the same prompt; never show paywalls during first-run onboarding before the core action; suppress prompts after a recent dismissal.

### 6. Measure and test

Track prompt views, click-through, purchase conversion by trigger, time from trigger to purchase, and refunds or early cancellations. Test one element at a time (trigger timing, value demonstration, plan default).

## Rules

- Show value before the ask; never paywall the first session's core action.
- State price, period, renewal, and trial terms plainly before purchase.
- Every paywall has a visible, non-shaming way to decline.
- Return users to their task after upgrading.
- Cap prompt frequency per user.

## Examples

**Design tool:** A generic "Go Pro" banner on every screen converted poorly. Replacing it with a contextual gate when users tried to export at high resolution — showing their own design in the export preview — raised upgrades and removed complaints about nagging.

**Meditation app:** Moving the subscription paywall from before onboarding to after the first guided session, with clear annual and monthly terms, reduced refund requests.

## Common Mistakes

- **Paywall on launch** before users know what the product does.
- **Feature lists instead of outcomes.**
- **Hidden or shaming decline options** ("No, I don't want to grow").
- **Unclear renewal terms**, leading to refunds and store rejections.
- **Same prompt every session.**

## When NOT to Use

- Setting price levels and tiers — use `design-pricing-strategy`.
- Public pricing pages — use `design-landing-page-copy`.
- Users never reach value at all — fix activation first with `design-onboarding-flow`.
