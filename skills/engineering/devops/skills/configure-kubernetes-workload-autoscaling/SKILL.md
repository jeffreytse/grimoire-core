---
name: configure-kubernetes-workload-autoscaling
description: Use when Kubernetes pods are over- or under-provisioned, HPA does not scale or thrashes, nodes sit mostly idle while pods are still pending, or you are setting CPU and memory requests and limits for a workload for the first time.
source: Kubernetes documentation — "Horizontal Pod Autoscaling", "Resource Management for Pods and Containers", "Pod Quality of Service Classes"; Kubernetes Autoscaler project — Vertical Pod Autoscaler and Cluster Autoscaler docs; Google Cloud, "Best practices for running cost-optimized Kubernetes applications on GKE"; google/skills gke-workload-scaling, gke-cost-optimization (Apache-2.0)
tags: [kubernetes, autoscaling, hpa, vpa, resource-requests, rightsizing, capacity]
related: [configure-kubernetes-workload-reliability, calculate-capacity-plan, optimize-cloud-spend, design-load-test, design-application-observability]
---

# Configure Kubernetes Workload Autoscaling

Rightsize resource requests from observed usage first, then add horizontal and vertical autoscaling on non-conflicting signals so the workload tracks demand without thrashing or starving.

## Why This Is Best Practice

**Adopted by:** The Kubernetes autoscaling stack (HPA, VPA, Cluster Autoscaler) and the cost-optimization guides from Google Cloud, AWS (EKS best practices) and Azure (AKS) all start from accurate requests and recommend HPA for replicas plus VPA recommendations for sizing.
**Impact:** Requests drive scheduling, bin-packing, HPA utilization math, and eviction order. Inflated requests waste nodes; missing or tiny requests cause noisy-neighbour throttling, OOM kills, and HPA percentages that mean nothing.
**Why best:** Static, guessed replica counts and requests are wrong for most of the day. Autoscaling on measured signals is the only approach that stays correct as traffic and code change.

Sources: Kubernetes docs (HPA, resource management, QoS); kubernetes/autoscaler VPA and Cluster Autoscaler docs; GKE cost-optimization best practices

## Steps

### 1. Measure before you size

Collect at least a representative period (a full day or weekly cycle) of per-container CPU and memory usage. Run VPA in recommendation-only mode (`updateMode: "Off"`) to get target values without restarts.

### 2. Set requests from percentiles, limits by resource type

- **CPU request**: around observed p90–p95 plus a buffer. Treat CPU limits with care — CFS throttling can add latency even when the node is idle; many teams omit CPU limits for latency-sensitive services and rely on requests plus quotas.
- **Memory request = memory limit** (or close): memory is not compressible; exceeding the limit is an OOM kill, and overcommitted memory makes eviction unpredictable.
- Requests equal to limits for both gives Guaranteed QoS — use for critical workloads.

### 3. Pick the HPA signal that tracks load

| Workload | Good signal |
|----------|-------------|
| CPU-bound web/API | CPU utilization (target 50–70% of request) |
| Queue consumer | Queue depth or lag per replica (external metric) |
| I/O- or latency-bound | Requests per second per pod, or concurrency |

CPU utilization is a percentage of the **request**, so HPA is only as good as step 2.

### 4. Bound and stabilize HPA

Set `minReplicas` ≥ 2 (≥ 3 if spreading across zones) and a `maxReplicas` your downstream dependencies and quotas can actually absorb. Use `behavior` to scale up fast and scale down slowly (stabilization window on scale-down) to avoid flapping.

### 5. Never let HPA and VPA fight over the same metric

If HPA scales on CPU, VPA must not also adjust CPU in `Auto` mode — each change moves the other's target. Common pattern: HPA on CPU or a custom metric; VPA in `Off` mode for recommendations, or controlling memory only.

### 6. Make the cluster able to follow

Enable a cluster/node autoscaler so pending pods get capacity. Set PodDisruptionBudgets so scale-down can drain safely, and make sure pods tolerate being rescheduled (graceful shutdown, no local state).

### 7. Validate under load

Run a load test that ramps past expected peak (`design-load-test`). Watch: time from load spike to new ready pods, p99 latency during scale-up, and whether scale-down causes errors. If scale-up is too slow, lower the target utilization or pre-warm with a higher `minReplicas` before known peaks.

### 8. Re-review regularly

Compare requests with usage periodically; flag workloads whose requests are several times their p95 usage, or that are repeatedly OOM-killed or CPU-throttled.

## Rules

- Every container declares CPU and memory requests.
- Memory limit at or near the memory request.
- HPA targets are percentages of requests — fix requests first.
- HPA and VPA never act on the same resource.
- `minReplicas` ≥ 2 for anything user-facing; `maxReplicas` bounded by downstream capacity.
- Prove scaling with a load test, not a config review.

## Examples

**API stuck at 2 replicas during peak:** HPA targeted 80% CPU, but the request was 2 cores while the pod used 0.4 — utilization never exceeded 20%. VPA recommendations put p95 at 0.5 cores; request set to 0.6, target 60%. HPA now scales from 3 to 14 during peak and p99 latency stays flat.

**Worker that thrashed:** HPA on CPU plus VPA `Auto` on CPU — each VPA resize changed HPA's denominator. Switched HPA to queue lag per replica, VPA to memory only. Replica count now follows backlog.

## Common Mistakes

- **No requests at all** — BestEffort pods, first to be evicted, HPA can't compute utilization.
- **Requests copied from a template** — 5–10x over-provisioning across the fleet.
- **Tight CPU limits on latency-sensitive services** — throttling shows up as tail latency.
- **Unbounded `maxReplicas`** — autoscaling into a database connection limit.
- **Aggressive scale-down** — flapping and connection churn.

## When NOT to Use

- Probes, PDBs and graceful shutdown — use `configure-kubernetes-workload-reliability`.
- Long-range capacity forecasting and budget — use `calculate-capacity-plan`.
- Account-wide cloud cost programs — use `optimize-cloud-spend`.
