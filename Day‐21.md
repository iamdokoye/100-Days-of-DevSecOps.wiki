
# Day 21: RBAC in Kubernetes

We’re moving into Kubernetes security — starting with **Role-Based Access Control (RBAC)**.  
RBAC is how Kubernetes controls **who can do what** in your cluster.  
It’s one of the first and most critical layers of Kubernetes security.

---

## 🔑 Why RBAC Matters in Kubernetes

- **Limits blast radius**: If one account is compromised, it can only do what its role allows.  
- **Follows Least Privilege Principle**: Give users and workloads only the permissions they need.  
- **Centralized Access Control**: Kubernetes RBAC policies define access across the entire cluster.  
- **Auditability**: All permissions are declarative and version-controlled.  

---

## 🧩 RBAC Components

- **Role** → Defines a set of permissions within a namespace.  
- **ClusterRole** → Defines a set of permissions cluster-wide.  
- **RoleBinding** → Assigns a Role to a user/group/service account in a namespace.  
- **ClusterRoleBinding** → Assigns a ClusterRole across the entire cluster.  
- **Subjects** → Users, groups, or service accounts that get the permissions.  

---

## ⚙️ Example RBAC Manifest

### Create a Role (namespace-scoped)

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

### Bind Role to a User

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

✅ **This gives user `jane` read-only access to pods in the `dev` namespace.**

---

### Using ClusterRole and ClusterRoleBinding

Use **ClusterRole** for cluster-wide permissions:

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

Bind it cluster-wide:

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

✅ **This allows the `myapp-sa` service account in `dev` namespace to view secrets across the cluster.**

---

## 🛡️ Best Practices

* Grant permissions to **service accounts**, not individual users.
* Use **separate namespaces** for environments (dev, staging, prod) and assign different roles.
* Review and prune roles regularly — don’t leave old bindings lingering.
* Combine RBAC with **network policies** and **admission controllers** for defense-in-depth.

---

## 📚 References

* [Kubernetes RBAC Documentation](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
* [Kubernetes RBAC: Improve the K8s security posture](https://www.cncf.io/blog/2024/11/08/kubernetes-rbac-improve-the-k8s-security-posture/?ajs_aid=c2766df7-45d4-4745-95cf-9c28a9f040a0)
* [Guide to Kubernetes RBAC – Concepts, Example & Best Practices](https://spacelift.io/blog/kubernetes-rbac)

---

## 📊 Visual: RBAC Workflow

```mermaid
flowchart TD
    A[User / Service Account] --> B[Role/ClusterRole]
    B --> C[RoleBinding/ClusterRoleBinding]
    C --> D[Kubernetes API Server]
    D --> E[Allowed or Denied Request]
```

---

✅ **Key Takeaway:**
RBAC is your first security gate in Kubernetes. By carefully defining roles and bindings, you can enforce **least privilege** and significantly reduce your cluster’s attack surface.

````