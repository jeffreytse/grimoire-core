---
name: design-service-blueprint
description: Use when an experience depends on people, processes, and systems behind the screen — support, operations, fulfillment, multi-channel handoffs — and failures show up as delays, broken promises, or inconsistent answers that a UI fix alone cannot solve; or when designing a new end-to-end service across teams and channels.
source: G. Lynn Shostack, "Designing Services That Deliver" (Harvard Business Review, 1984); Mary Jo Bitner, Amy Ostrom & Felicia Morgan, "Service Blueprinting — A Practical Technique for Service Innovation" (California Management Review, 2008); Marc Stickdorn et al., "This Is Service Design Doing" (O'Reilly, 2018); Nielsen Norman Group, "Service Blueprints — Definition" (Gibbons, 2017); owl-listener/designer-skills service-blueprint and experience-map (MIT)
tags: [service-blueprint, service-design, frontstage-backstage, operations, cross-functional, designer, omnichannel]
related: [design-user-journey-map, design-user-persona, apply-design-thinking, design-raci-matrix]
---

# Design Service Blueprint

Map one service scenario across customer actions, frontstage and backstage actions, support processes, and physical evidence, separated by the lines of interaction, visibility, and internal interaction, to find and fix where delivery breaks.

## Why This Is Best Practice

**Adopted by:** Introduced by Shostack in HBR, developed into a practical method by Bitner and colleagues at Arizona State's Center for Services Leadership, and now the standard service-design tool used by government digital services, banks, healthcare, and consultancies.
**Impact:** Blueprints reveal the backstage causes of front-end pain — handoffs, manual steps, missing data — and give operations, engineering, and design one shared map to fix them.
**Why best:** Journey maps show what the user feels but stop at the screen. A blueprint connects each user step to the people and systems that deliver it, so fixes target root causes rather than symptoms.

Sources: Shostack (HBR, 1984); Bitner, Ostrom & Morgan (CMR, 2008); Stickdorn et al. (2018); NN/g (2017)

## Steps

### 1. Scope one scenario

A specific situation with a start and end: "customer reports a damaged delivery and receives a replacement". Whole-product blueprints become unreadable.

### 2. Gather inputs

Journey research, staff interviews and shadowing (support, operations), process docs, system diagrams, analytics and ticket data. Frontline staff know the backstage steps nobody documented.

### 3. Lay out the lanes

1. **Physical evidence** — what the customer sees or receives (screens, emails, packages, receipts)
2. **Customer actions**
— line of interaction —
3. **Frontstage actions** — staff or system actions the customer experiences directly
— line of visibility —
4. **Backstage actions** — staff or system actions the customer doesn't see
— line of internal interaction —
5. **Support processes** — internal tools, third parties, policies, data stores

### 4. Map the current state

Walk the scenario step by step across all lanes. Add arrows for dependencies and handoffs. Add time per step and wait times where known.

### 5. Mark failure points and waits

Flag where steps fail, stall, or depend on manual work; where frontstage promises something backstage cannot deliver; where customers repeat information. Note emotional lows from journey research above the relevant steps.

### 6. Validate with the people who run it

Review with operations, support, and engineering. They will correct backstage steps and surface workarounds.

### 7. Design the future state

Redesign to remove handoffs, automate backstage steps, align promises with capability, and add evidence that reassures customers (status updates). Assign each change an owner.

### 8. Zoom out when needed

For multi-touchpoint ecosystems, start with a broader experience map (phases, channels, touchpoints across the relationship) to choose which scenarios deserve blueprints.

## Rules

- One scenario per blueprint.
- Current state before future state.
- Every frontstage step traces to the backstage and support steps that enable it.
- Build it with frontline staff, not just the product team.
- Every identified failure point gets an owner or an explicit acceptance.

## Examples

**Refund request:** Blueprint showed the support agent (frontstage) promised "refund in 3 days", but backstage finance batched refunds weekly and the support tool had no refund status. Fix: refund status exposed in the support tool, promise text driven by actual batch date, customer email on completion.

**Clinic appointments:** Patients re-entered insurance details at check-in because the booking system (support) didn't sync with the front-desk system. The fix was an integration, not a UI redesign.

## Common Mistakes

- **Blueprinting the whole business** at once.
- **Only the happy path** — failures live in exceptions.
- **Skipping frontline staff** — backstage lanes are guesses.
- **Treating it as a deliverable** rather than a working tool for owners.
- **Confusing it with a journey map** — omitting backstage and support lanes.

## When NOT to Use

- Purely digital, single-screen problems with no operational dependency — use a user flow or usability testing.
- Understanding emotions and needs before designing — start with `design-user-journey-map`.
- Assigning responsibilities once processes are known — use `design-raci-matrix`.
