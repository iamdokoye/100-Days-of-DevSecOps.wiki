# Day 25: 🚧 Mini Project – Secure a Kubernetes Cluster

We’ve spent the last few days diving deep into Kubernetes security — RBAC, API protection, network policies, and pod security standards.  
Now it’s time to **put it all together** in a hands-on mini project: securing a basic Kubernetes cluster from multiple attack angles.

---

## 🎯 Project Goal

Harden a Kubernetes cluster by applying DevSecOps security best practices across:
1. **Access control**
2. **API security**
3. **Network segmentation**
4. **Pod security**
5. **Monitoring and auditing**

This is a small but complete demonstration of **defense-in-depth** for Kubernetes.

---

## 🧱 Cluster Setup

You can use any local or cloud setup:
- **Minikube** (for local testing)
- **Kind** (Kubernetes in Docker)
- **Managed cluster** (EKS, GKE, or AKS)

Example (Kind cluster):
```bash
kind create cluster --name secure-cluster
kubectl get nodes
```

---

🧩 Step 1: Secure Access with RBAC

Create namespace-based roles and bindings.

```
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: dev
subjects:
- kind: User
  name: jane
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

✅ Enforces least privilege access per user and namespace.


---

🧠 Step 2: Secure API Server

If running a managed cluster:

Restrict public API access (EKS/GKE private endpoint)

Enable TLS and etcd encryption

Turn on audit logging


Example (EKS):

```
aws eks update-cluster-config \
  --resources-vpc-config endpointPublicAccess=false
```

✅ Prevents unauthorized external access and logs every API call.


---

🌐 Step 3: Apply Network Policies

Limit pod-to-pod communication.

```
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

✅ Only frontend pods can reach backend pods — everything else is denied.


---

🧩 Step 4: Enforce Pod Security Standards

Label namespaces to enforce the Restricted policy.

```
kubectl label namespace production \
  pod-security.kubernetes.io/enforce=restricted
```

✅ Blocks pods running as root or with privileged access.


---

🔍 Step 5: Enable Audit Logging

Enable Kubernetes audit logs (in local clusters, via kube-apiserver flags):

```
--audit-log-path=/var/log/kubernetes/audit.log
--audit-policy-file=/etc/kubernetes/audit-policy.yaml
```

✅ Gives visibility into who did what and when.


---

📈 Step 6: Integrate Continuous Scanning

Integrate Trivy for vulnerability scanning in your CI/CD pipeline.

```
trivy image myapp:latest
```

✅ Detects known vulnerabilities in base images and dependencies.


---

📊 Visual: Kubernetes Defense-in-Depth Layers

```mermaid
graph TD
    A[User Access] -->|RBAC| B[API Server Security]
    B -->|Network Segmentation| C[Network Policies]
    C -->|Pod Hardening| D[Pod Security Standards]
    D -->|Visibility| E[Audit Logging]
    E -->|Continuous Scanning| F[CI/CD Trivy Scans]
```

---

🧩 Optional Add-ons

Deploy Falco for runtime security alerts.

Add OPA Gatekeeper for custom compliance rules.

Use Prometheus + Grafana for security metrics dashboards.



---

🧠 Outcome

By the end of this mini project, you will have:

A secure Kubernetes cluster running isolated workloads.

Automated enforcement of access, pod, and network rules.

Continuous visibility into potential misconfigurations.


This forms the foundation for secure production-grade DevSecOps clusters.


---

✅ Key Takeaway:
A “secure” cluster isn’t a one-time setup — it’s a living system.
Defense-in-depth means layering multiple, automated controls that continuously protect your workloads.