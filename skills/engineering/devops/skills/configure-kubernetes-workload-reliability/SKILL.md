---
name: configure-kubernetes-workload-reliability
description: Use when deploying or reviewing a production Deployment or StatefulSet on Kubernetes, or when pods drop traffic during rollouts, node drains, or cluster upgrades — restarts loop under load, requests fail while new pods start, or a drain evicts every replica of a service at once.
source: Kubernetes documentation — "Configure Liveness, Readiness and Startup Probes", "Specifying a Disruption Budget for your Application", "Pod Topology Spread Constraints", "Pod Lifecycle — Termination of Pods"; Google Cloud, GKE best practices for reliability; Burns, Beda & Hightower, "Kubernetes Up & Running" (3rd ed., 2022); google/skills gke-reliability, gke-statefulset-without-probes, gke-unprotected-statefulset (Apache-2.0)
tags: [kubernetes, health-probes, pod-disruption-budget, graceful-shutdown, topology-spread, high-availability]
related: [apply-kubernetes-security, review-kubernetes-top10, configure-kubernetes-workload-autoscaling, plan-kubernetes-cluster-upgrade, design-deployment-strategy, design-slo]
---

# Configure Kubernetes Workload Reliability

Give every production workload the four controls Kubernetes needs to keep it serving through restarts, rollouts, and node maintenance: correct probes, a disruption budget, zone/node spreading, and graceful shutdown.

## Why This Is Best Practice

**Adopted by:** The Kubernetes project documentation, GKE, EKS and AKS production-readiness guidance all prescribe probes, PodDisruptionBudgets (PDBs), topology spread, and SIGTERM handling as baseline settings for any replicated workload.
**Impact:** Without them, the scheduler and the eviction API cannot tell a healthy pod from a starting one, so routine events — a rolling update, an autoscaler scale-down, a node upgrade — turn into user-visible errors. With them, those events become invisible.
**Why best:** The alternatives (relying on default restart behavior, a single replica, or manual cordon-and-drain) depend on humans timing maintenance correctly. These controls let the platform enforce availability automatically, every time.

Sources: Kubernetes docs (probes, PDBs, topology spread, pod termination); GKE reliability best practices; Burns et al., *Kubernetes Up & Running* (2022)

## Steps

### 1. Separate the three probe questions

| Probe | Question | Failure action | Endpoint should check |
|-------|----------|----------------|-----------------------|
| Startup | Has the process finished booting? | Keep waiting, then restart | Same as liveness |
| Readiness | Can this pod take traffic right now? | Remove from Service endpoints | Local readiness: warm caches loaded, own dependencies reachable if essential |
| Liveness | Is the process wedged beyond self-recovery? | Restart container | Process-local only (event loop responsive) |

Never put a downstream dependency (database, other service) in the liveness check — a DB blip would restart every pod at once and turn a partial outage into a total one.

### 2. Size probe timings from measured behavior

- Startup probe: `failureThreshold × periodSeconds` ≥ worst observed cold start (plus margin). This replaces long `initialDelaySeconds` on liveness.
- Readiness: short period (5–10 s) so pods leave rotation quickly.
- Liveness: conservative (several failures over tens of seconds) so GC pauses or load spikes don't trigger restarts.
- Set `timeoutSeconds` above the endpoint's p99 under load.

### 3. Add a PodDisruptionBudget to every multi-replica workload

Use `maxUnavailable: 1` (or a percentage) for most services; use `minAvailable` only when you need a quorum (e.g. 2 of 3 for a consensus store). Check the PDB is satisfiable: `minAvailable` equal to replica count blocks every drain and stalls node upgrades.

### 4. Pair StatefulSet PDBs with readiness probes

A PDB counts a pod as available when it is Ready. Without a readiness probe, a replacement StatefulSet pod is "Ready" the instant its container starts — before it has rejoined its cluster or replayed its log — so the next eviction proceeds and quorum is lost. Every PDB-protected StatefulSet needs a readiness probe that reflects real membership.

### 5. Spread replicas across failure domains

Use `topologySpreadConstraints` on `topology.kubernetes.io/zone` (and `kubernetes.io/hostname`) with `maxSkew: 1`. Use `whenUnsatisfiable: ScheduleAnyway` unless strict zonal HA is a hard requirement. Run at least 2 replicas (3 for zone-redundancy) for anything user-facing.

### 6. Handle termination gracefully

On SIGTERM the app should: fail readiness, stop accepting new connections, finish in-flight work, then exit. Endpoint removal propagates asynchronously, so add a short `preStop` sleep (a few seconds) before shutdown begins, and set `terminationGracePeriodSeconds` above your longest in-flight request or job step.

### 7. Set resource requests

Requests determine scheduling and eviction order. Pods without requests are BestEffort and evicted first under node pressure. Set requests from observed usage (see `configure-kubernetes-workload-autoscaling`).

### 8. Verify with a real disruption

In staging, run a rolling restart and drain a node while a load generator hits the service. Zero errors and no PDB-blocked drains = done.

## Rules

- Liveness checks only the process itself; never a dependency.
- Use a startup probe instead of a long liveness initial delay.
- Every workload with 2+ replicas gets a satisfiable PDB.
- Every PDB-protected StatefulSet has a readiness probe.
- Spread replicas across zones and nodes.
- Handle SIGTERM: fail readiness, drain, exit within the grace period.

## Examples

**API that errored on every deploy:** Pods had no readiness probe and the app took 20 s to load config; rollouts sent traffic to cold pods. Added a readiness probe on `/readyz` (returns 200 after config load), a startup probe allowing 60 s, and a 5 s `preStop` sleep. Rolling restarts under load now produce zero 5xx.

**Three-node StatefulSet that lost quorum during a node upgrade:** It had a PDB (`maxUnavailable: 1`) but no readiness probe, so each replacement pod counted as available immediately and the upgrade evicted the next member before the previous one had rejoined. Added a readiness probe that passes only once the member has caught up with the cluster; upgrades now proceed one member at a time.

## Common Mistakes

- **Liveness probe hitting the database** — cascading restarts during a DB incident.
- **Same endpoint and thresholds for liveness and readiness** — pods get killed instead of just drained.
- **`minAvailable: 100%` or equal to replicas** — drains and upgrades hang forever.
- **No preStop delay** — requests routed to a pod that has already stopped listening.
- **Single replica with a PDB** — either blocks drains or provides no protection.

## When NOT to Use

- Batch Jobs or CronJobs that are designed to be retried — use Job `backoffLimit` and checkpointing instead.
- Cluster-level disaster recovery and backups — use `design-disaster-recovery-plan`.
- Security hardening of pod specs — use `apply-kubernetes-security`.
