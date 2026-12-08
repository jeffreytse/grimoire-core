---
name: plan-project-schedule
description: Use when a project or initiative with several workstreams, people, or dependencies needs a realistic timeline — deadlines keep slipping, nobody knows which tasks hold up the end date, or stakeholders need to see milestones and progress on a Gantt chart.
source: Project Management Institute, "A Guide to the Project Management Body of Knowledge" (PMBOK Guide) — work breakdown structure and schedule management; Kelley & Walker (1959), critical path method; Henry Gantt (1910s), Gantt chart
tags: [project-schedule, gantt-chart, work-breakdown-structure, critical-path, milestones, project-planning]
related: [design-risk-register, plan-sprint, apply-seven-step-problem-solving, apply-monte-carlo-risk-simulation, design-raci-matrix]
---

# Plan Project Schedule

Break the work into deliverable-based packages, estimate and link them by dependencies, find the critical path, and show it as a Gantt chart with milestones that is updated as work progresses.

## Why This Is Best Practice

**Adopted by:** The work breakdown structure, dependency-based scheduling and critical path method are core practices in PMI's PMBOK Guide and PRINCE2, and are standard in construction, engineering, defense, consulting and large IT programs. Gantt charts are the default view in project tools such as Microsoft Project, Smartsheet, Asana, Jira timelines and Monday.com. The critical path method was developed by Kelley and Walker at DuPont and Remington Rand in the late 1950s and is still the basis of schedule analysis.
**Impact:** The critical path identifies the chain of dependent tasks that determines the earliest finish date — a delay on it delays the project, while other tasks have slack. Knowing it lets managers focus attention and resources on the few tasks that actually control the deadline instead of treating every task as urgent.
**Why best:** The alternatives — a task list with dates, or a deadline worked backwards without dependencies — hide which tasks drive the end date and make every slip a surprise. A deliverable-based breakdown with linked dependencies shows the real earliest finish, where slack exists, and the impact of each delay.

Sources: PMI, PMBOK Guide (7th ed., 2021) and Practice Standard for Scheduling; Kelley & Walker, "Critical-Path Planning and Scheduling" (1959)

## Steps

### 1. Define scope and deliverables

Write the project goal, final deliverables, deadline constraints, and what is out of scope. Agree them with the sponsor.

### 2. Build the work breakdown structure (WBS)

Decompose deliverables into work packages — the smallest units with a clear output and a single owner, typically a few days to two weeks of effort. Organize by deliverable, not by department. Together the packages must cover 100% of the scope.

### 3. Estimate durations

Have the people doing the work estimate each package. For uncertain work use three-point estimates (optimistic, most likely, pessimistic); expected ≈ (O + 4M + P) / 6. Note assumptions.

### 4. Link dependencies

For each package, record what must finish before it can start (finish-to-start is most common). Include external dependencies — approvals, vendor deliveries, other teams.

### 5. Find the critical path

Calculate the longest chain of dependent tasks from start to finish; its length is the earliest finish date. Tasks off the path have slack (float). Most tools calculate this automatically once dependencies are linked.

### 6. Set milestones and draw the Gantt chart

Add milestones at key decision points and deliveries (zero-duration markers). Show tasks as bars on a timeline, dependencies as links, the critical path highlighted, and owners on each bar.

### 7. Level resources and add buffer

Check that no person is over-allocated; shift tasks with slack first. Add schedule buffer before key milestones in proportion to risk (`design-risk-register`, `apply-monte-carlo-risk-simulation`) — don't pad every task.

### 8. Baseline, track and update

Save the approved schedule as the baseline. Update progress weekly; compare actuals with baseline, re-check the critical path (it can move), and report milestone status.

## Rules

- Break work down by deliverables; packages have one owner and a clear output.
- The WBS covers 100% of scope.
- Every task has linked dependencies; no free-floating dates.
- Know and monitor the critical path.
- Estimates come from the people doing the work.
- Baseline the plan and update it weekly.

## Examples

**Website relaunch in 12 weeks:** WBS: content, design, development, migration, testing, launch. Dependencies: design approval → front-end build → testing → launch; content writing runs in parallel with 3 weeks of slack. Critical path: design → build → testing = 11 weeks, leaving 1 week of buffer before launch. When design approval slipped 4 days, the team knew immediately the launch was at risk and added a second front-end developer.

## Common Mistakes

- **Task list without dependencies:** no way to see which delays matter.
- **Department-based breakdown:** work between teams falls through the cracks.
- **Top-down estimates:** dates set by the deadline, not by the work.
- **Padding every task:** hidden slack gets used up (Parkinson's law); keep buffer visible at milestones.
- **Plan never updated:** the Gantt chart describes a project that no longer exists.

## When NOT to Use

- Exploratory or rapidly changing work (product discovery, early software) — use iterative planning (`plan-sprint`).
- Small tasks of a few days with one person — a checklist is enough.
- Ongoing operations with no defined end — use operating cadences and KPIs instead.
