---
name: audit-single-points-of-failure
description: Use when a business process, team, project, or personal setup depends on one person, supplier, system, account, or document with no backup — and losing it would stop critical work — so you need to find these single points of failure and add redundancy or buffers.
source: Site Reliability Engineering practice — eliminating single points of failure (Beyer et al., "Site Reliability Engineering," Google, 2016); ISO 22301 business continuity management (2019) — business impact analysis; Eliyahu Goldratt, "Critical Chain" (1997) — project buffers; bus factor / truck factor concept in software teams
tags: [single-point-of-failure, redundancy, business-continuity, key-person-risk, buffers, resilience]
related: [apply-antifragile-design, audit-strategic-dependency, design-sop, design-risk-register, plan-project-schedule]
---

# Audit Single Points of Failure

Map the critical activities, find every component — person, supplier, system, account, piece of knowledge — whose loss alone would stop them, and add backups, documentation, cross-training, or buffers in order of impact.

## Why This Is Best Practice

**Adopted by:** Eliminating single points of failure is a core principle of reliability engineering (Google SRE) and business continuity standards (ISO 22301), which require a business impact analysis. Software teams track the "bus factor" (how many people could leave before a project stalls). Critical-chain project management adds explicit buffers on critical paths.
**Impact:** Many outages and business disruptions trace to one component without backup: a single admin holding credentials, one supplier, one server. Studies of open-source projects (Avelino et al., 2016) found most popular GitHub projects have a truck factor of one or two. Cross-training and documentation reduce key-person risk; buffers cut schedule overruns from single delays.
**Why best:** The alternatives — assuming components won't fail, or reacting after the loss — turn ordinary events (illness, resignation, vendor outage) into crises. A systematic audit finds hidden dependencies cheaply in advance.

Sources: Beyer, Jones, Petoff & Murphy, *Site Reliability Engineering* (2016); ISO 22301:2019; Goldratt, *Critical Chain* (1997); Avelino et al., "A Novel Approach for Estimating Truck Factors," ICPC (2016)

## Steps

### 1. List critical activities

What must keep working: payroll, order fulfillment, customer support, deployments, cash access.

### 2. Map dependencies for each

People, skills, suppliers, systems, accounts, credentials, documents, and physical assets each activity needs.

### 3. Mark components with no backup

| Component | Activity | Backup? | Impact if lost | Time to recover |
|-----------|----------|---------|----------------|-----------------|
| Finance lead (only person with bank access) | Payroll | No | High | Weeks |
| Single packaging supplier | Fulfillment | No | High | 6 weeks |
| Main laptop, no cloud backup | All personal work | No | Medium | Days |

### 4. Prioritize by impact and likelihood

Fix high-impact, slow-recovery items first.

### 5. Add redundancy or buffers

- People: cross-train, document procedures (`design-sop`), shared access.
- Suppliers: qualify a second source (`audit-strategic-dependency`).
- Systems: backups, failover, tested restores.
- Schedules: time buffers on the critical path.

### 6. Test the backups

Run drills: have the backup person do the task, restore from backup, switch suppliers on a small order. Re-audit yearly or after big changes.

## Rules

- Every critical activity has no single irreplaceable component.
- Backups must be tested, not assumed.
- Knowledge counts as a dependency — document it.
- Credentials and access are shared securely, never held by one person.
- Re-audit after organizational changes.

## Examples

**Small e-commerce company:** Audit finds only the founder can access the payment account, one developer knows the deployment process, and one supplier makes the packaging. Actions: add a second account admin with secure credential sharing, document deployment and have another developer run it monthly, qualify a second supplier with a small order. When the developer goes on leave, deployments continue.

## Common Mistakes

- **Untested backups:** restores that fail when needed.
- **Ignoring people risk:** focusing only on systems.
- **Undocumented knowledge:** expertise in one head.
- **Shared passwords insecurely:** fixing one risk by creating another.
- **One-time audit:** new dependencies accumulate.

## When NOT to Use

- Non-critical activities where downtime is cheap.
- Full enterprise continuity programs — use ISO 22301 planning.
- Strategic external dependencies — use `audit-strategic-dependency`.
