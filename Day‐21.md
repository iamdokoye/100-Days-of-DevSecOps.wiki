# Day 21: Role-Based Access Control (RBAC) in Kubernetes

We’re entering the **Kubernetes Security** phase of the challenge — starting with **Role-Based Access Control (RBAC)**.  
RBAC defines *who can do what* within your Kubernetes cluster, acting as the foundation of access security.

---

## 🔑 Why RBAC Is Crucial

Kubernetes RBAC enforces **least privilege access** — ensuring users, applications, and workloads can perform *only* the actions they’re authorized to.  

Benefits:
- 🧩 **Reduced blast radius** — one compromised account can’t take down the cluster.  
- 🔒 **Stronger security posture** — permissions are explicitly defined, not implied.  
- 🧾 **Better auditability** — declarative access control makes compliance easier.  
- ⚙️ **Fine-grained control** — define who can read, write, or modify resources at namespace or cluster level.  

---

## ⚙️ Key RBAC Components

| Component | Description | Scope |
|------------|--------------|--------|
| **Role** | Defines permissions for resources within a namespace. | Namespace |
| **ClusterRole** | Defines permissions that apply cluster-wide. | Cluster |
| **RoleBinding** | Grants a Role to a user/group/service account within a namespace. | Namespace |
| **ClusterRoleBinding** | Grants a ClusterRole cluster-wide. | Cluster |
| **Subject** | The user, group, or service account being granted permissions. | — |

---

## 🧩 Example RBAC Configuration

### Create a Role (Namespace-Level)
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
````

### Bind the Role to a User

```yaml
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

✅ This gives user **Jane** read-only access to Pods in the **dev** namespace.

---

### Cluster-Wide Example (Secrets Access)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: view-secrets
rules:
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get", "list"]
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: view-secrets-binding
subjects:
- kind: ServiceAccount
  name: myapp-sa
  namespace: dev
roleRef:
  kind: ClusterRole
  name: view-secrets
  apiGroup: rbac.authorization.k8s.io
```

✅ The service account **myapp-sa** in the `dev` namespace can now view secrets cluster-wide.

---

## 🧠 Best Practices

* Assign permissions to **service accounts**, not human users.
* Enforce **least privilege** — start restrictive, then expand if needed.
* Regularly **review and prune** old roles and bindings.
* Use **namespaces** to isolate environments.
* Combine RBAC with **Network Policies** and **Admission Controllers** for layered defense.

---

## 📚 References

* [Kubernetes RBAC Documentation](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

---

## 📊 Visual: RBAC Workflow

```mermaid
flowchart TD
    A[User or Service Account] --> B[Role / ClusterRole]
    B --> C[RoleBinding / ClusterRoleBinding]
    C --> D[Kubernetes API Server]
    D --> E[Request Allowed or Denied]
```

---

✅ **Key Takeaway:**
RBAC is your *first security boundary* in Kubernetes.
Define it intentionally, review it regularly, and integrate it into your cluster setup — not as a patch, but as part of your architecture.

```
