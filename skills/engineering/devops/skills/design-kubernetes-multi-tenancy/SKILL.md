---
name: design-kubernetes-multi-tenancy
description: Use when several teams, environments, or customers will share one Kubernetes cluster and you must decide how to isolate them — one team's runaway job starves others, everyone has cluster-admin, namespaces can talk to each other freely, or nobody can say what each team's workloads cost.
source: Kubernetes documentation — "Multi-tenancy", "Resource Quotas", "Limit Ranges", "Network Policies", "Using RBAC Authorization"; Google Cloud, "GKE enterprise multi-tenancy best practices"; CNCF Multi-Tenancy Working Group materials; google/skills gke-multitenancy (Apache-2.0)
tags: [kubernetes, multi-tenancy, namespaces, rbac, resource-quotas, network-policy, cost-allocation]
related: [apply-kubernetes-security, review-kubernetes-top10, design-platform-engineering-model, configure-kubernetes-workload-autoscaling, design-cloud-network-segmentation]
---

# Design Kubernetes Multi-Tenancy

Choose the isolation model per tenant type, then give each tenant a namespace boundary enforced by least-privilege RBAC, quotas, default limits, default-deny networking, and cost labels.

## Why This Is Best Practice

**Adopted by:** The Kubernetes multi-tenancy documentation and the managed-Kubernetes providers (GKE, EKS, AKS) all describe the same layered model: namespaces as the unit of tenancy, enforced by RBAC, ResourceQuota, LimitRange and NetworkPolicy, with dedicated nodes or clusters reserved for hard isolation.
**Impact:** Shared clusters cut control-plane and idle-capacity overhead, but without these controls a single tenant can exhaust cluster resources, read another tenant's secrets, or reach its services.
**Why best:** Cluster-per-team is simple but expensive and multiplies upgrade and policy work; a shared cluster with no guardrails is cheap until the first noisy-neighbour or cross-tenant incident. Layered namespace isolation gets most of the savings with bounded blast radius.

Sources: Kubernetes docs (multi-tenancy, quotas, LimitRange, NetworkPolicy, RBAC); GKE enterprise multi-tenancy guide; CNCF Multi-Tenancy WG

## Steps

### 1. Classify tenants and pick an isolation model

| Model | Isolation | Use when |
|-------|-----------|----------|
| Namespace per team/app | Soft (RBAC + quotas + network policy) | Trusted internal teams |
| Dedicated node pool per tenant | Medium (separate kernels/nodes) | Noisy, sensitive, or special-hardware workloads |
| Cluster per tenant | Hard | Untrusted tenants, regulatory separation, distinct upgrade cadences |

Kubernetes namespaces share the kernel and control plane — they are not a security boundary against hostile code. Untrusted customer code needs node- or cluster-level isolation (or sandboxed runtimes).

### 2. Standardize namespace provisioning

Create tenant namespaces from a template (GitOps or a platform controller), never by hand, so every namespace gets the same RBAC, quota, limits, network policy, and labels on creation.

### 3. Grant least-privilege RBAC

Bind groups from your identity provider, not individual users. Use namespace-scoped `Role`/`RoleBinding`; reserve `ClusterRole` bindings for platform admins. Never bind anything to `system:authenticated` or `system:unauthenticated`. Separate deploy (CI service account) from read (humans) where possible.

### 4. Cap consumption with ResourceQuota

Set quotas on requests and limits for CPU and memory, object counts (pods, services, load balancers, PVCs), and storage. Quotas make one tenant's runaway job a local problem.

### 5. Set defaults with LimitRange

Once a quota exists, pods without requests are rejected. A LimitRange supplies `defaultRequest` and `default` values (and min/max bounds). If you set `min`/`max`, also set defaults — otherwise pods without explicit resources fail admission.

### 6. Default-deny network traffic

Apply a default-deny ingress (and ideally egress) NetworkPolicy to every tenant namespace, then allow intra-namespace traffic, ingress from the ingress controller, DNS, and named cross-tenant dependencies explicitly. Confirm the cluster's CNI actually enforces NetworkPolicy.

### 7. Enforce policy at admission

Use Pod Security Admission (`restricted` for tenants) and a policy engine (OPA Gatekeeper, Kyverno) to require labels, block privileged pods and host paths, and restrict which node pools a namespace can schedule onto.

### 8. Allocate cost

Label every namespace with team, cost center, and environment; enable the provider's cost allocation or a tool such as OpenCost to report spend by namespace and label. Showback first, chargeback when numbers are trusted.

## Rules

- Namespace is the unit of tenancy; namespaces are not a hard security boundary.
- Namespaces are created from a template, never by hand.
- RBAC is group-based and namespace-scoped.
- Every tenant namespace has a quota, a LimitRange with defaults, and default-deny network policy.
- Untrusted code gets dedicated nodes or clusters.
- Every namespace carries cost-allocation labels.

## Examples

**Five product teams on one cluster:** Namespace per team from a Kustomize template: group RoleBindings (edit for the team, view for support), quota of 40 CPU / 160 GiB requests, LimitRange defaults of 250m/256Mi, default-deny with allows for ingress-nginx and kube-dns, `team` and `cost-center` labels. A team's runaway CronJob later hit its quota and failed alone; other teams were unaffected.

**SaaS running customer-supplied scripts:** Namespace isolation rejected as insufficient; scripts run in a dedicated node pool with a sandboxed runtime, taints that only that namespace tolerates, and no egress except an allowlisted proxy.

## Common Mistakes

- **Everyone is cluster-admin "for now"** — no tenant boundary exists.
- **Quota without LimitRange defaults** — existing manifests suddenly fail admission.
- **NetworkPolicies on a CNI that ignores them** — false sense of isolation.
- **Treating namespaces as a security boundary for hostile code.**
- **Hand-created namespaces** — drift; half of them lack quotas.

## When NOT to Use

- Single-team clusters — use `apply-kubernetes-security` for hardening.
- Pod-level hardening and image security — use `apply-kubernetes-security`.
- Organizing cloud accounts and projects above the cluster — use `design-cloud-landing-zone`.
