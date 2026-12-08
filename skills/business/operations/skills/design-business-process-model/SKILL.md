---
name: design-business-process-model
description: Use when a business process needs to be documented, analyzed, or redesigned — hand-offs between teams are unclear, people describe the same process differently, rules live in people's heads, or a system is about to be built or bought to support the process.
source: Object Management Group (OMG), Business Process Model and Notation (BPMN) 2.0 (2011; ISO/IEC 19510:2013); Thomas H. Davenport, "Process Innovation" (1993)
tags: [bpmn, process-modeling, business-process, swimlane-diagram, process-redesign, handoffs]
related: [audit-process-efficiency, design-sop, design-business-architecture, design-raci-matrix, design-business-capability-map]
---

# Design Business Process Model

Model a process from a defined trigger to a defined outcome in BPMN — roles in lanes, decisions as gateways, hand-offs explicit — first as it is, then as it should be.

## Why This Is Best Practice

**Adopted by:** BPMN 2.0 is the OMG standard for process modeling and is published as ISO/IEC 19510. It is supported by the major process and automation tools (Camunda, Signavio/SAP, Bizagi, ARIS, Microsoft Visio) and used by process-excellence and enterprise architecture teams across banking, insurance, manufacturing and government. Process modeling of the current state before redesign is a standard step in Lean Six Sigma and business process reengineering practice.
**Impact:** A shared notation removes the ambiguity of ad-hoc flowcharts: business, analysts and developers read the same diagram the same way, and BPMN models can be executed directly by process engines. Modeling the as-is process typically exposes the hand-offs, waits and rework loops where most process time and errors occur.
**Why best:** The alternatives — text procedures, ad-hoc flowcharts, or jumping straight to a new system — leave hand-offs and decision rules implicit. A BPMN model makes who does what, in what order, under which rules visible and checkable, so redesign targets the real bottlenecks and system requirements come from the process rather than the vendor's defaults.

Sources: OMG, BPMN 2.0 specification (formal/2011-01-03); ISO/IEC 19510:2013; Davenport, "Process Innovation: Reengineering Work through Information Technology" (Harvard Business School Press, 1993)

## Steps

### 1. Set the scope

Name the process with verb + object ("Approve purchase request"). Define the start trigger, the end outcome(s), the customer of the process, and what is out of scope. One process should fit one page at its top level.

### 2. Choose the level of detail

| Level | Audience | Shows |
|-------|----------|-------|
| Overview | Executives | 5–10 main steps, no lanes |
| Operational | Process owners, teams | Lanes per role, decisions, hand-offs, exceptions |
| Executable | Developers, automation | Data, system tasks, events, timers |

Pick one level per diagram; link to sub-processes for more detail.

### 3. Model the as-is with the people who do the work

Walk through real recent cases with participants. Use the core BPMN elements:

| Element | Use |
|---------|-----|
| Start / end event | Trigger and outcome |
| Task | One unit of work by one role ("Review request") |
| Pool / lane | Organization / role performing the task |
| Exclusive gateway | One path chosen by a rule ("Amount > $10k?") |
| Parallel gateway | Paths happening at the same time |
| Message flow | Communication between pools (e.g., with the customer) |
| Intermediate timer event | Waits and deadlines |

Name tasks verb + object; label every gateway outflow with its condition.

### 4. Annotate pain points

Mark on the diagram: hand-offs between lanes, wait times, rework loops, manual re-entry of data, and unclear decision rules. Add volumes and times where known.

### 5. Design the to-be

Remove steps that add no value, reduce hand-offs, make decision rules explicit, run independent steps in parallel, and automate where the rule is clear. Check each change against the process goal (time, cost, quality, compliance).

### 6. Validate and assign ownership

Walk the to-be through normal and exception cases with participants. Assign a process owner, link to RACI (`design-raci-matrix`) and to SOPs for task detail (`design-sop`).

## Rules

- Every process has one start trigger and named end outcomes.
- One task = one role doing one thing, named verb + object.
- Every gateway outflow has a condition label.
- Model the as-is before designing the to-be.
- One level of detail per diagram.
- Every process has a named owner.

## Examples

**Purchase approval:** As-is shows the request passing between requester, manager, finance and procurement six times, with a 4-day average wait at finance for requests under $1k. To-be: exclusive gateway "Amount < $1k?" routes small requests to automatic approval within budget; finance reviews only larger ones. Average cycle time drops from 7 days to 2.

## Common Mistakes

- **Modeling the ideal as the as-is:** the real workarounds disappear, and so do the problems.
- **Spaghetti diagrams:** too much detail at one level — split into sub-processes.
- **Unlabeled gateways:** readers can't tell which path applies when.
- **System-centric models:** screens and clicks instead of business work.
- **No owner:** the model is accurate for a month, then drifts.

## When NOT to Use

- Describing what the business does at a stable level — use `design-business-capability-map`.
- Step-by-step instructions for one task — use `design-sop`.
- Measuring an existing process's efficiency without redesign — use `audit-process-efficiency`.
- Highly variable knowledge work (research, creative work) where the sequence isn't repeatable.
