---
name: write-product-sunset-announcement
description: Use when the decision to retire a product, feature, plan, or service is made and customers must now be told — whether a short in-app notice or a full phased communication — and the draft is vague about dates, hides the reason, understates migration effort, or leaves customers asking "what do I do now?"
source: Microsoft, "Microsoft Lifecycle Policy" and published retirement announcements; Google Cloud, "Deprecation policy" (advance notice commitments); Cisco, "End-of-Life Policy" (EoL bulletin milestones); Nielsen Norman Group, writing guidance on plain language for users; deanpeters/Product-Manager-Skills eol-message (CC BY-NC-SA 4.0)
tags: [product-sunset, end-of-life, customer-communication, deprecation-notice, migration, product-manager]
related: [plan-product-sunset, write-release-note, plan-api-deprecation, write-positioning-statement]
---

# Write a Product Sunset Announcement

Write a right-sized retirement message that says plainly what is ending, why, when each change happens in the customer's terms, where the customer lands, and exactly what they need to do next.

## Why This Is Best Practice

**Adopted by:** Major vendors (Microsoft, Google Cloud, Cisco, Atlassian, Salesforce) publish retirement notices with dated milestones, rationale, migration path, and support contacts; Google Cloud's terms commit to advance notice for deprecations of covered services.
**Impact:** Clear dates and actions reduce the support wave and churn that follow vague or surprising retirements; naming the landing place keeps customers moving instead of stalling.
**Why best:** The usual failure modes — burying the news, corporate-speak rationale, "EOM 3/2027" jargon, and understated migration effort — erode trust far more than the retirement itself.

Sources: Microsoft Lifecycle Policy; Google Cloud deprecation policy; Cisco EoL bulletins; NN/g plain-language guidance

## Steps

### 1. Size the message

| Size | When | Shape |
|------|------|-------|
| Brief | Few users, low impact, simple path | In-app notice or short email, 2–3 dates |
| Standard | Paying customers, migration required | Email + help article + FAQ |
| Full | Large revenue, contracts, partners | Phased comms, key-account letters, all gates in a table |

Default to Standard; size up with blast radius (customers, revenue, contracts, integrations).

### 2. Choose the transition path — it sets the emphasis

- **Replacement** — continuity: what carries forward, what improves.
- **Migration** — mechanics: what the customer must do, by when, how much work; be honest about effort.
- **Graceful exit** — dignity: honest reason, data export, generous notice, real alternatives including competitors.

If there is no transition plan yet, stop — do not send.

### 3. Draft in this order

1. **Headline sentence** — what is ending and the key date, in the first two lines.
2. **What happens to you** — impact in the customer's terms.
3. **Why** — the real reason, framed around customer benefit where honest; no euphemism.
4. **Where you land** — the replacement or alternatives and how they compare.
5. **Timeline** — each gate in plain words ("you can keep using it, but we won't ship fixes after 31 March 2027").
6. **What we'll do to help** — migration tools, extended support, credits, data export.
7. **What you need to do** — a numbered action list with deadlines.
8. **Who to contact** — a named channel, not a generic inbox.

### 4. Define gates in customer terms

Don't print "EOS/EOM/EOL" alone. Pair each with its consequence: can't buy more, no fixes, stops working, data deleted.

### 5. Segment if impact differs

Heavy users, admins, integrators, and light users may need different versions or an extra section. Key accounts get a personal conversation before the broadcast.

### 6. Pressure-test

Read it as the angriest affected customer: Is the date unmissable? Is the effort honest? Is there a clear next step? Does support have the same text and FAQ? Remove any promise the plan doesn't fund.

### 7. Plan reminders

Schedule reminders before each gate, targeted at customers who haven't migrated.

## Rules

- Lead with what is ending and when — never bury it.
- Every date comes with its customer consequence.
- Always give a landing place and a concrete action list.
- Be honest about migration effort and the real reason.
- Support and sales have the message before customers do.

## Examples

**Standard, migration path:** "On 30 June 2027 we're retiring Classic Dispatch. Your jobs, crews, and history move to Dispatch Board, which adds route optimization. Most teams finish setup in about an hour. Before 31 March, open Settings → Migrate and follow the three-step wizard; your account manager can run it with you." Followed by a dated table: new sign-ups end now; fixes end 31 March; Classic switches off 30 June; data export available until 30 September.

**Graceful exit:** Route Optimizer retired with no successor; message states the cost reason plainly, offers 12 months' notice and CSV export, and names two third-party tools that integrate with the remaining product.

## Common Mistakes

- **Burying the news** below a paragraph of company praise.
- **Jargon gates** — "EOM 3/2027" with no explanation.
- **"Seamless migration"** when it takes a week of admin work.
- **No action list** — customers don't know what to do.
- **Hiding the business reason** — customers infer a worse one.

## When NOT to Use

- Deciding whether and how to retire — use `plan-product-sunset`.
- Announcing new features or changes — use `write-release-note`.
- Deprecating an API for developers — use `plan-api-deprecation`.
