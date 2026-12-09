---
name: apply-lightweight-formal-methods
description: Use when designing or changing concurrent, distributed, or state-machine logic where a subtle bug would be costly — replication, locking, leader election, payment or workflow state transitions, retries — and tests are unlikely to hit the rare interleavings where it breaks.
source: Chris Newcombe et al., "How Amazon Web Services Uses Formal Methods," Communications of the ACM (2015); Leslie Lamport, "Specifying Systems" (2002) — TLA+; Hillel Wayne, "Practical TLA+" (2018); pstack (statechart, create-formal-verification-skill), MIT
tags: [formal-methods, tla-plus, model-checking, distributed-systems, concurrency, state-machines]
related: [apply-idempotent-operations, apply-shared-state-separation, design-event-driven-architecture, apply-change-impact-analysis, apply-illegal-states-unrepresentable]
---

# Apply Lightweight Formal Methods

Write a small formal model of the critical design — states, actions and the properties that must always hold — and let a model checker explore every interleaving to find bugs before the code is written or changed.

## Why This Is Best Practice

**Adopted by:** Amazon Web Services reported using TLA+ on core systems including S3, DynamoDB and EBS (Newcombe et al., CACM 2015); Microsoft (Azure Cosmos DB), MongoDB, Elastic, Intel and others have published TLA+ use for protocols and concurrency. Lamport's TLA+ and model checkers such as TLC and Alloy are the standard tools; "lightweight" use — small models of the risky part, not full proofs — is the common industrial practice.
**Impact:** Newcombe et al. reported that formal specifications found subtle, serious bugs in AWS designs that had passed reviews and extensive testing — including bugs requiring long, unlikely sequences of events — and that engineers then made aggressive optimizations with confidence. Model checking explores interleavings exhaustively within bounds, which tests rarely reach.
**Why best:** The alternatives — design reviews and tests alone — miss rare race conditions and failure orderings that surface only in production. A focused model checks the design itself, where fixes are cheapest.

Sources: Newcombe, Rath, Zhang, Munteanu, Brooker & Deardeuff, "How Amazon Web Services Uses Formal Methods," CACM 58(4) (2015); Lamport, "Specifying Systems" (Addison-Wesley, 2002); Wayne, "Practical TLA+" (Apress, 2018); backnotprop/pstack `statechart`

## Steps

### 1. Pick the part where bugs cost most and tests reach least

Concurrency, distribution, failure handling and multi-step state transitions — not the whole system. Ask: what bug here would be catastrophic and hard to reproduce?

### 2. Write the properties first

State what must always be true (safety: "two nodes never both believe they are leader," "money is never debited twice") and what must eventually happen (liveness: "every accepted order is eventually shipped or refunded").

### 3. Model states and actions abstractly

In TLA+ (or PlusCal, Alloy, or a property-based state-machine test for lighter cases), model the essential variables and the actions that change them, including failures: crashes, message loss, duplication, reordering, timeouts and retries. Leave out details irrelevant to the properties.

### 4. Model-check with small bounds

Run the checker (e.g., TLC) with small numbers of nodes, messages and steps. Most design bugs appear with tiny configurations.

### 5. Read counterexamples and fix the design

When a property fails, the checker gives the shortest trace that breaks it. Fix the design, update the model, and re-check. Draw the trace as a sequence diagram to explain it to the team.

### 6. Keep model and code aligned

Store the model with the code; update it when the design changes; reference it in design docs and code reviews. Translate checked invariants into runtime assertions or property-based tests.

## Rules

- Model only the risky part, abstractly.
- Write safety and liveness properties before modeling.
- Include failures: crashes, loss, duplication, reordering, retries.
- Check with small bounds first.
- Fix the design from the counterexample, then re-check.
- Keep the model in the repository and in sync with the design.

## Examples

**Payment retry with idempotency keys:** Property: "a customer is never charged twice for one order." Model: client, payment service and provider; actions include timeouts, retries, duplicate delivery and service crash after charging but before recording. TLC finds a 7-step trace where a crash between "charge" and "record key" leads to a double charge on retry. Fix: record the idempotency key before calling the provider with a pending state; re-check passes.

## Common Mistakes

- **Modeling everything:** months of work, abandoned model.
- **No failure actions:** a model of the happy path proves little.
- **Properties written after the fact:** the model confirms what you assumed.
- **Model drifts from code:** false confidence.
- **Treating bounded checks as proofs:** state what bounds were checked.

## When NOT to Use

- Simple CRUD logic or UI code — tests and types suffice.
- When no one can maintain the model — start with property-based tests of state machines.
- Purely performance questions — use benchmarks and load tests.
