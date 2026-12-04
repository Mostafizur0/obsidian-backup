---
title: "Kubernetes NetworkPolicy: Default policyTypes Behavior"
tags:
  - kubernetes
  - networking
  - network-policy
  - security
  - devops
aliases:
  - K8s NetworkPolicy policyTypes
  - Default Ingress and Egress in NetworkPolicy
created: 2026-12-04
---
[[Network policies]]
# Kubernetes NetworkPolicy: Default `policyTypes` Behavior

> [!summary] Core Rule
> If `policyTypes` is omitted from a Kubernetes `NetworkPolicy`, Kubernetes **always sets `Ingress` by default**, and only sets `Egress` if the policy contains one or more `egress` rules.

---

## 1. Quick Reference Matrix

| `policyTypes` Specified? | `egress` Rules Present? | Effective `policyTypes` | Inbound (`Ingress`) Behavior | Outbound (`Egress`) Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **No** | **No** | `["Ingress"]` | Isolated (Allowlist only) | Unrestricted (unless restricted by another policy) |
| **No** | **Yes** | `["Ingress", "Egress"]` | Isolated (Allowlist only; **blocks all if `ingress` is omitted**) | Isolated (Allowlist only) |
| **Yes** (`["Egress"]`) | **Yes / No** | `["Egress"]` | Unrestricted (unless restricted by another policy) | Isolated (Allowlist only) |

> [!tip] Official Documentation
> For full specification details, refer to the [Kubernetes Network Policies Documentation](https://kubernetes.io/docs/concepts/services-networking/network-policies/).

---

## 2. Practical Examples

Assume all examples below target a pod with the label `app: api`.

### Scenario A: Omitting `policyTypes` with NO `egress` rules
In this manifest, `policyTypes` is omitted and there is no `egress` block.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-only
spec:
  podSelector:
    matchLabels:
      app: api
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
```

* **What Kubernetes sets:** `policyTypes: ["Ingress"]`
* **Result:** Only `frontend` pods can send traffic *into* the `api` pod. Because `Egress` is not set, the `api` pod can still send outbound traffic anywhere (e.g., to databases or external APIs).

---

### Scenario B: Omitting `policyTypes` WITH `egress` rules (The Common Trap)
Here, `policyTypes` is still omitted, but an `egress` block is added to allow outbound traffic to a database.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-egress-only-mistake
spec:
  podSelector:
    matchLabels:
      app: api
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: database
```

* **What Kubernetes sets:** `policyTypes: ["Ingress", "Egress"]`
* **Result:** Outbound traffic is restricted to the `database` pod as intended.

> [!warning] Unintended Side Effect
> Because Kubernetes automatically adds `Ingress` and no `ingress` rules were defined in the YAML, **all inbound traffic to the `api` pod is now completely blocked**.

---

### Scenario C: Explicitly Defining `policyTypes` (The Fix)
To restrict *only* outbound traffic without accidentally blocking inbound traffic, declare `policyTypes` explicitly:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-egress-only-fixed
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: database
```

* **What Kubernetes sets:** `policyTypes: ["Egress"]`
* **Result:** Outbound traffic is restricted to the `database` pod, and inbound traffic remains unaffected.

---

## 3. Why Is This Rule Implemented This Way?

Kubernetes implements this behavior to maintain **backward compatibility** with older API versions while enforcing a **default-deny security posture**.

### 1. Backward Compatibility (Historical Context)
* When `NetworkPolicy` was first introduced (`extensions/v1beta1` in Kubernetes 1.3), **only `Ingress` rules existed**. Neither `policyTypes` nor `egress` had been implemented yet.
* Creating a `NetworkPolicy` with an empty `spec` (no `ingress` rules) was the standard way to create a **default-deny-all** ingress policy.
* When `Egress` and `policyTypes` were added later (Kubernetes 1.7/1.8), changing the default behavior of manifests that omitted `policyTypes` would have broken existing default-deny policies and exposed clusters to unintended inbound traffic.

### 2. The Allowlist (Default-Deny) Security Model
* Kubernetes `NetworkPolicy` is strictly **additive (allowlist-based)**—there are no explicit "deny" rules.
* Once a pod is selected by a `NetworkPolicy` for a direction (`Ingress` or `Egress`), Kubernetes switches that pod from **"allow everything"** to **"deny everything except what is explicitly listed."**
* When Kubernetes automatically attaches `policyTypes: ["Ingress"]` to a policy without an `ingress:` block, the allowlist for inbound traffic is empty—blocking 100% of inbound connections.

### 3. Safe Defaults for Egress
* When `egress` rules are present without `policyTypes`, Kubernetes infers intent and activates `Egress` enforcement so those rules take effect.
* When no `egress` rules are written and `policyTypes` is omitted, Kubernetes leaves `Egress` off so an ingress-only policy does not accidentally sever a pod's outbound DNS or external API connectivity.

---

## 4. Best Practices Checklist

- [ ] **Always specify `policyTypes` explicitly** in every `NetworkPolicy` manifest to prevent implicit side effects.
- [ ] When creating a **default-deny egress** policy, explicitly declare `policyTypes: ["Egress"]` with an empty `egress: []` (or omitted `egress` field).
- [ ] Remember to explicitly allow **DNS traffic (UDP/TCP port 53)** whenever `Egress` isolation is enabled on a pod, or service discovery will fail.
