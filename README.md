# Kubernetes 3-Tier App — Defense in Depth

A three-tier application (**frontend → backend → database**) on Kubernetes, secured with **four independent layers of security**: network segmentation, container hardening, egress control, and access control (RBAC).

By default Kubernetes is permissive — every pod can talk to every other pod, containers often run as root, pods can reach the internet freely, and any identity can act on the cluster. This project locks all of that down and **proves each control with a test**.

![Architecture](architecture.svg)

## The Four Security Layers

| Layer | File | Protects against | Proof |
|-------|------|------------------|-------|
| **1. Network policies (ingress)** | `network-policies.yaml` | Lateral movement between tiers | Rogue pod blocked from DB; backend allowed |
| **2. Container hardening** | `secure-pod.yaml` | A compromised container doing damage | Runs as `uid=1000`, read-only filesystem |
| **3. Egress control** | `egress-policy.yaml` | Data exfiltration to the internet | DB tier can't reach `example.com` |
| **4. RBAC** | `rbac.yaml` | An over-privileged identity | Reader SA: `list=yes`, `delete=no` |

Together these apply defense in depth across **four dimensions** — inbound traffic, container runtime, outbound traffic, and cluster permissions.

![Network policies in the cluster](getnetwork.png)

## The Tiers

| Tier | Image | Exposure | Reachable by |
|------|-------|----------|--------------|
| **frontend** | nginx (2 replicas) | NodePort (public) | Anyone — entry point |
| **backend** | httpd (2 replicas) | ClusterIP (internal) | Only frontend, port 80 |
| **database** | redis (1 replica) | ClusterIP (internal) | Only backend, port 6379 |

Flow: `user → frontend → backend → database`. Nothing reaches a tier except the tier directly above it.

---

## Layer 1 — Network Policies (Ingress)

`network-policies.yaml` builds zero-trust segmentation in four steps:

1. **`default-deny-all`** — every pod rejects all ingress by default. Nothing is open until explicitly allowed.
2. **`allow-to-frontend`** — frontend is the public entry point; it accepts traffic from anyone.
3. **`allow-frontend-to-backend`** — backend accepts traffic **only** from `tier: frontend`, port 80.
4. **`allow-backend-to-database`** — database accepts traffic **only** from `tier: backend`, port 6379.

Access is granted by **pod identity (labels)**, not IP. A rule says "allow from `tier: backend`", so any pod with that label is trusted and any pod without it is not.

**Proof:**
```bash
# Rogue pod (no valid label) -> database: BLOCKED
kubectl run attacker --image=busybox --restart=Never -- sleep 3600
kubectl exec attacker -- nc -zv -w 3 database 6379
# => Connection timed out

# Backend-labeled pod -> database: ALLOWED
kubectl run backend-test --image=busybox --labels="tier=backend" --restart=Never -- sleep 3600
kubectl exec backend-test -- nc -zv -w 3 database 6379
# => database (10.x.x.x:6379) open
```
Same image, same command — the only difference is the `tier=backend` label. That is identity-based access control.

![Network policy proof](networkpolicy.png)

## Layer 2 — Container Hardening (securityContext)

`secure-pod.yaml` locks the container runtime down: non-root user, no privilege escalation, read-only root filesystem, all Linux capabilities dropped, and CPU/memory limits.

**Proof:**
```bash
kubectl exec secure-app -- id
# => uid=1000 ...            (not root)

kubectl exec secure-app -- touch /test-file
# => Read-only file system   (cannot write)
```
If this container is ever compromised, the attacker has no root, cannot write to disk, cannot escalate privileges, and cannot exhaust node resources.

## Layer 3 — Egress Control

`egress-policy.yaml` restricts **outbound** traffic from the database tier. Only DNS (port 53) is allowed; everything else — including the internet — is denied. This closes a data-exfiltration path: a compromised database can't phone home.

**Proof:**
```bash
# Before the policy: DB tier can reach the internet
kubectl exec db-test -- wget -qO- --timeout=3 http://example.com   # => HTML returned

# After applying egress-policy.yaml:
kubectl exec db-test -- wget -qO- --timeout=3 http://example.com   # => download timed out
```

## Layer 4 — RBAC (Access Control)

`rbac.yaml` creates a ServiceAccount that can only **read** pods (`get/list/watch`) — it cannot delete or create them. This is least privilege at the cluster-permissions level: an identity gets exactly the rights it needs, nothing more.

**Proof:**
```bash
kubectl auth can-i list pods   --as=system:serviceaccount:default:pod-reader-sa   # => yes
kubectl auth can-i delete pods --as=system:serviceaccount:default:pod-reader-sa   # => no
```

![RBAC proof](rbac.png)

---

## Deploy Everything

```bash
kubectl apply -f three-tier.yaml
kubectl apply -f network-policies.yaml
kubectl apply -f secure-pod.yaml
kubectl apply -f egress-policy.yaml
kubectl apply -f rbac.yaml

kubectl get pods
kubectl get networkpolicy
```

## Files

```
three-tier.yaml        # frontend + backend + database (Deployments + Services)
network-policies.yaml  # Layer 1: default-deny + least-privilege ingress
secure-pod.yaml        # Layer 2: container hardening (securityContext + limits)
egress-policy.yaml     # Layer 3: restrict outbound traffic from the DB tier
rbac.yaml              # Layer 4: least-privilege ServiceAccount / Role / RoleBinding
architecture.svg       # diagram of tiers and allowed traffic
```

## Notes / Next Steps

- NetworkPolicies require a CNI that enforces them (Calico, Cilium, etc.).
- Hardened `securityContext` settings (non-root, read-only FS) can break images that expect root; production apps should be built to run unprivileged.
- Natural extensions: TLS between tiers, Pod Security Admission, secrets in an external store, and IaC security scanning (e.g. `kubesec`, `checkov`) in CI.
- This is the Kubernetes counterpart to a manually-built and Terraform-defined AWS 3-tier architecture — the same defense-in-depth philosophy applied across cloud and container layers.

## Author

**Batikan Avsar** — Computer Engineering student 

- GitHub: [batikanavsar000](https://github.com/batikanavsar000)
