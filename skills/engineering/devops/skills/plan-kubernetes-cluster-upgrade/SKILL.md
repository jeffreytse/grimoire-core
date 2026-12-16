---
name: plan-kubernetes-cluster-upgrade
description: Use when a Kubernetes cluster is approaching end of support, a minor-version upgrade is scheduled or overdue, auto-upgrades surprised the team, or a previous upgrade broke workloads through removed APIs, stuck node drains, or incompatible add-ons.
source: Kubernetes documentation — "Version Skew Policy", "Deprecated API Migration Guide", "Safely Drain a Node"; Kubernetes release notes; Google Cloud, GKE "Cluster upgrades" and "Maintenance windows and exclusions" docs; Amazon EKS best practices guide (cluster upgrades); google/skills gke-upgrades (Apache-2.0)
tags: [kubernetes, cluster-upgrade, version-skew, deprecated-apis, maintenance-windows, node-pools]
related: [configure-kubernetes-workload-reliability, design-deployment-strategy, write-sre-runbook, audit-infra-drift, design-gitops-workflow]
---

# Plan Kubernetes Cluster Upgrade

Treat cluster upgrades as a routine, rehearsed change: stay on a supported release track, clear removed APIs and add-on incompatibilities first, upgrade the control plane then node pools through lower environments, and keep workloads disruption-tolerant so the upgrade is boring.

## Why This Is Best Practice

**Adopted by:** The upstream Kubernetes version-skew policy and deprecation guide, and the upgrade playbooks published for GKE, EKS and AKS, all prescribe the same sequence: check API removals and add-on compatibility, control plane first, nodes after, lower environments before production.
**Impact:** Kubernetes ships minor releases a few times a year with roughly a year of upstream patch support per minor; managed providers force-upgrade clusters that fall out of support. Teams that defer upgrades end up making multi-version jumps under deadline pressure — the riskiest way to do it.
**Why best:** Small, frequent, rehearsed upgrades keep each change's blast radius small and keep the team practiced; "never touch it" accumulates API removals and forces an emergency upgrade later.

Sources: Kubernetes docs (version skew policy, deprecated API migration guide, safely drain a node); GKE upgrade and maintenance docs; EKS best practices guide

## Steps

### 1. Establish context

Record current and target versions per cluster, environment tier, managed vs self-managed, release channel, and sensitive workloads (stateful sets, GPU/batch jobs, operators, admission webhooks).

### 2. Choose a release cadence, not a date

On managed platforms, enroll in a release channel and control timing with maintenance windows and exclusions rather than pinning versions. Exclusions only block automatic upgrades, have provider-defined maximum durations, and are overridden for end-of-support or critical security fixes — design for that.

### 3. Respect version skew

Control plane minors upgrade one at a time (N → N+1). Nodes (kubelet) may trail the control plane by a limited number of minors (check the current skew policy) and must never be newer. Plan multi-step paths explicitly.

### 4. Clear removed APIs before upgrading

Scan manifests, Helm charts, and live objects for API versions removed in the target release (e.g. with `kubent`, `pluto`, or the provider's deprecation insights). Migrate them in Git first; an upgrade with removed APIs in use breaks deploys afterwards even if running pods survive.

### 5. Check add-on and operator compatibility

Ingress controllers, CNI, CSI drivers, service mesh, cert-manager, operators, and admission webhooks each have supported Kubernetes ranges. Upgrade them to compatible versions first. A failing webhook with `failurePolicy: Fail` can block all pod creation.

### 6. Make workloads disruption-tolerant

Before node upgrades, confirm every critical workload has ≥ 2 replicas, readiness probes, and a satisfiable PDB (`configure-kubernetes-workload-reliability`). PDBs that allow zero disruptions stall upgrades.

### 7. Pick a node-pool strategy per pool

| Pool type | Strategy |
|-----------|----------|
| Stateless | Surge (add extra nodes, `maxUnavailable: 0`), higher surge for speed |
| Stateful / databases | Conservative surge (one node at a time) or blue-green |
| Fixed-capacity accelerators | Unavailable-first (no spare capacity to surge) during a low-traffic window |
| Mission-critical, needs fast rollback | Blue-green node pools: cut over, keep old pool until verified |

Upgrade less critical pools first as a canary.

### 8. Progress through environments

Dev → staging → production, with soak time and smoke tests between. Upgrade a production canary cluster before the fleet if you run several.

### 9. Write the runbook and rollback plan

Pre-checks, commands, verification (nodes Ready, system pods healthy, error rates and latency vs baseline), and rollback steps. Know your provider's rollback limits — control-plane minor downgrades are often unsupported, so node-pool rollback and blue-green are your real safety nets.

## Rules

- Stay on a supported version; upgrade every minor, don't skip years.
- Removed APIs and add-on compatibility are fixed before the upgrade, in Git.
- Control plane before nodes; respect skew limits.
- Lower environments first, with soak time.
- Workloads must tolerate node drains before you start.
- Every upgrade has a written runbook with rollback.

## Examples

**Cluster two minors behind and near end of support:** Plan: (1) migrate three charts using removed `policy/v1beta1` and `autoscaling/v2beta2` APIs; (2) upgrade ingress controller and cert-manager to versions supporting the target; (3) control plane N→N+1, soak 2 days in staging; (4) N+1→N+2; (5) node pools: stateless surge 3 at a time, database pool blue-green. Production done in one maintenance window with no customer-facing errors.

**Upgrade stuck for hours:** A PDB with `minAvailable: 1` on a single-replica deployment blocked every drain. Scaled to 2 replicas and changed to `maxUnavailable: 1`; drain resumed.

## Common Mistakes

- **Pinning versions to avoid upgrades** — ends in a forced multi-version jump.
- **Upgrading without scanning for removed APIs** — deploys fail after the upgrade.
- **Ignoring webhooks and operators** — cluster-wide admission failures.
- **Overly strict PDBs** — drains never complete.
- **Production first because "it's just a patch".**

## When NOT to Use

- Application release rollouts — use `design-deployment-strategy`.
- Building a new cluster from scratch — cluster design is out of scope here.
- Workload-level reliability settings alone — use `configure-kubernetes-workload-reliability`.
