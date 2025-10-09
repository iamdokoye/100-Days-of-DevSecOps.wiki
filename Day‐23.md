

# Day 23: Network Policies in Kubernetes

In Kubernetes, once pods are running inside a cluster, **they can talk to each other by default** — across namespaces and workloads.  
That’s great for development, but in production, it’s a serious **security risk**.

Today, I explored how **Network Policies** provide fine-grained control over traffic between pods, namespaces, and external endpoints — acting as the Kubernetes equivalent of a firewall.

---

## 🔐 Why Network Policies Matter

- 🧱 They control **which pods can communicate** with which.  
- 🔒 They reduce **lateral movement** in case of a pod compromise.  
- 🧩 They enforce **zero trust networking** inside clusters.  
- ⚙️ They support **defense-in-depth** alongside RBAC and admission controllers.  

By default, Kubernetes allows **all-to-all communication**, so if one pod is compromised, an attacker could move laterally to others. Network policies prevent that.

---

## ⚙️ Network Policy Basics

A **NetworkPolicy** defines:
- **Pod selectors** (which pods the policy applies to)
- **Ingress rules** (who can talk *to* the pod)
- **Egress rules** (who the pod can talk *to*)
- **Namespace selectors** (allowing traffic across namespaces)

Once any NetworkPolicy is applied to a pod, **only explicitly allowed traffic** is permitted — everything else is denied.

---

## 🧩 Example: Restrict Ingress to a Pod

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
```

✅ This policy allows only frontend pods to talk to backend pods on port 8080.
All other pods are denied access.


---

## Example: Restrict Egress Traffic

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: restrict-egress
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 10.0.0.0/24
    ports:
    - protocol: TCP
      port: 443
```

✅ This allows API pods to reach only specific IP ranges (10.0.0.0/24) over HTTPS.


---

### 🧠 Best Practices

Start with deny-all policies and open access gradually.

Use namespaces to group workloads logically and isolate environments.

Combine pod labels and namespace selectors for flexibility.

Always test policies carefully — one mistake can block critical traffic.

Use tools like Cilium, Calico, or Weave Net for advanced network policy enforcement and observability.



---

📊 Visual: Network Policy Flow

```mermaid
flowchart TD
    A[Pod A: Compromised] -->|Tries to reach| B[Pod B]
    B -->|Policy Check| C{Allowed?}
    C -- No --> D[Connection Denied 🚫]
    C -- Yes --> E[Connection Established ✅]
```
---

📚 References

[Kubernetes Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

[Cilium Network Policy Guide](https://docs.cilium.io/en/stable/policy/)

[Calico Network Policy Examples](https://projectcalico.docs.tigera.io/security/calico-network-policy)

[CIS Kubernetes Benchmark: Network Segmentation](https://www.cisecurity.org/benchmark/kubernetes)



---

✅ Key Takeaway:
Network Policies turn Kubernetes into a zero-trust environment — pods must explicitly request access to communicate.
