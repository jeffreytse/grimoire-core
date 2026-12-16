---
name: plan-tiered-product-launch
description: Use when a product, feature, variant, or plan is about to go to market and sales, support, marketing, operations, legal, and partners all need to be ready at once — especially when every launch gets the same heavy (or the same thin) treatment, nobody has defined what "ready" means, or launches slip because one function learned about it last.
source: Pragmatic Institute, "Pragmatic Framework" (launch and readiness boxes); Gary Klein, "Performing a Project Premortem", HBR 2007; PMI, "PMBOK Guide" 7th ed. 2021 (RACI); Atlassian Team Playbook, "DACI decision-making framework"; deanpeters/Product-Manager-Skills launch-plan (CC BY-NC-SA 4.0)
tags: [product-launch, launch-tiers, go-no-go, launch-readiness, product-manager, cross-functional, go-to-market]
related: [design-launch-success-metrics, plan-production-launch, design-go-to-market, write-release-note, apply-premortem, apply-raci-matrix]
---

# Plan a Tiered Product Launch

Size the launch to an agreed tier, then plan readiness function by function with named owners, separate launch dates, and go/no-go criteria agreed before the gate.

## Why This Is Best Practice

**Adopted by:** Launch tiering (Tier 1/2/3 or equivalent) is standard in product-marketing practice taught by Pragmatic Institute and used by most B2B software and hardware companies with a product-marketing function; cross-functional readiness checklists and formal go/no-go gates are standard in stage-gate product development and PMI project practice.
**Impact:** Tiering concentrates scarce launch effort on the launches that carry revenue, regulatory, or installed-base risk, instead of spreading it evenly; pre-agreed go/no-go criteria stop gate meetings from turning into negotiations; a premortem surfaces failure modes the team is otherwise reluctant to voice (Klein).
**Why best:** The common alternatives — "launch = ship the code", or one giant checklist applied to everything — either leave sales and support unprepared or make the checklist noise that everyone ignores. A tier plus function-owned readiness makes the effort proportional and the ownership explicit.

Sources: Pragmatic Institute, Pragmatic Framework; Klein, HBR (Sept 2007); PMBOK Guide 7th ed.; Atlassian DACI play

## Steps

### 1. Confirm scope and the driving date

Write one sentence on what is launching, to whom, and what external date drives it (event, contract, season, regulation). If the date is arbitrary, say so — it changes how hard it should be defended.

### 2. Score the tier

Rate each criterion low / medium / high with a one-line reason:

| Criterion | Question |
|-----------|----------|
| Revenue and margin at stake | How much money moves if this goes well or badly? |
| Newness to the customer | Do customers have to learn, buy, or decide something new? |
| Newness to the company | New channel, business model, production process, or market? |
| Regulatory and safety exposure | New certifications, privacy, contractual terms? |
| Installed-base impact | Does it replace, cannibalize, or coexist with what customers own? |
| Channel impact | Do partners need training, stock, pricing, or contracts? |

Map to a tier:

| | Tier 1 — Full | Tier 2 — Standard | Tier 3 — Light |
|---|---|---|---|
| Typical | New platform, market, or business model | Major feature, variant, adjacent segment | Minor feature, fix, price-list entry |
| Functions | All, full depth | Most, lighter depth | Release note, internal notice |
| Gates | Formal go/no-go (often two) | One gate | None unless compliance is touched |

Default to Tier 2 and argue up or down. Watch for tier inflation (everything is Tier 1) and tier deflation (a risky change labeled Tier 3 to skip work). Split scores are allowed: a Tier 2 launch can carry a Tier 1 compliance workload.

### 3. Set separate dates

Name, at minimum: **announce**, **orderable / available**, **first delivery or first customer live**, and **full support everywhere you sell**. Make each gap deliberate. Announcing long before availability stalls sales of the current product (the Osborne effect).

### 4. Build readiness by function

One row per function, each with a named person (not a department), the deliverable, and the due date relative to announce:

- Sales and channel — briefed and trained before customers hear; quoting/config tools updated; partners told early enough for their own cycles.
- Support and service — trained, runbooks and escalation paths live, capacity sized for the launch wave.
- Operations / supply / infrastructure — capacity and lead times confirmed against a realistic forecast.
- Pricing and commercial — price, packaging, billing, and quoting entries approved and loaded.
- Legal and compliance — terms, privacy, security, certifications. A missing certificate stops shipment regardless of everything else.
- Docs and training — customer docs in every language and market you sell into.
- Marketing — messaging from the positioning statement, web, collateral, press.
- Internal enablement — order handling, finance, customer success know what changes for them.

Use RACI for the work and a single accountable decider (DACI "Approver") for the go/no-go.

### 5. Agree go/no-go criteria before the gate

Write 4–8 binary criteria per gate ("support trained: yes/no", "certification received: yes/no", "P1 bugs open: 0"). Mark which are blocking and which are acceptable with a mitigation. Get the approver to sign the criteria now, not on gate day.

### 6. Run a premortem

Ask: "It is three months after launch and it failed. Why?" Collect reasons independently, cluster them, and turn the top three into checklist rows or metrics to watch.

### 7. Hold the gate and hand off to measurement

At the gate, score each criterion green/amber/red on a readiness scorecard. Decide go, go-with-conditions, or slip. Hand the premortem drivers to `design-launch-success-metrics` so the launch is judged on them afterwards.

## Rules

- Every launch gets a tier, agreed and written down; Tier 2 is the default.
- Owners are named people, never departments.
- Separate announce, availability, first delivery, and full support dates.
- Go/no-go criteria are binary and agreed before the gate.
- Sales and support are ready before customers hear, not after.
- One accountable approver for the go/no-go decision.

## Examples

**SaaS SSO add-on for enterprise plan:** Scored medium revenue, low newness, medium channel impact → Tier 2. One gate with five criteria (billing SKU live, support runbook, docs, sales brief, security review). Announce and availability on the same day; full support same week.

**New industrial sensor generation:** High on revenue, regulatory, and installed-base impact → Tier 1. Four dates spread over five months; two gates (order intake, first shipment). Premortem surfaced "partners still stocking old model" → added a partner sell-down row and a channel inventory metric.

## Common Mistakes

- **Every launch is Tier 1** — the checklist becomes noise and the real Tier 1 gets no extra attention.
- **One date for everything** — orders open before support or parts exist.
- **Criteria written on gate day** — the gate becomes a negotiation.
- **"Marketing owns it"** — a department is not an owner.
- **Treating technical readiness as launch readiness** — the code shipping is one row out of eight.

## When NOT to Use

- Technical production readiness (monitoring, rollback, capacity) — use `plan-production-launch`.
- Choosing target market, channels, and pricing model — use `design-go-to-market`.
- Defining how launch success is measured afterwards — use `design-launch-success-metrics`.
- Retiring a product — use `plan-product-sunset`.
