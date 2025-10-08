
# Day 22: Securing Kubernetes API Server Access

The **Kubernetes API server** is the brain of your cluster — the single entry point that controls everything.  
If it’s exposed or misconfigured, it becomes an attacker’s easiest way to compromise your entire system.  

Today, I explored **how to secure access to the Kubernetes API server** — one of the most critical aspects of cluster hardening.

---

## 🔑 Why Securing the API Server Matters

- The API server authenticates *every* request to the cluster.  
- Attackers who gain API access can create, delete, or modify any resource.  
- Many breaches begin with **open or poorly secured Kubernetes APIs** (especially in cloud environments).  

So, the goal is simple: **authenticate strictly, authorize minimally, and encrypt everything**.

---

## ⚙️ Core Security Layers

### 1. **Authentication**
The API server supports multiple authentication methods:
- **X.509 client certificates**
- **Bearer tokens**
- **Service Account tokens**
- **OpenID Connect (OIDC)** for identity providers (like Okta or Google)

🔐 **Tip:** Disable unused authentication methods to reduce attack surface.

---

### 2. **Authorization**
Use **RBAC (Role-Based Access Control)** to decide *who can do what*.
- Combine with namespaces for better isolation.
- Enforce the principle of least privilege.

Example (enforcing least privilege for a CI pipeline):
```yaml
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  namespace: ci
  name: deployer
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["create", "update", "get"]
```

---

### 3. Encryption

- Enable TLS for all API server communications (--tls-cert-file, --tls-private-key-file).

- Use etcd encryption for sensitive data at rest (secrets, configmaps).

--encryption-provider-config=/etc/kubernetes/encryption-config.yaml
 
- Rotate keys periodically.



---

### 4. Network Access Control

- Restrict API server access using firewall rules or security groups.
 
- Allow only trusted IPs (bastion hosts, CI/CD runners).

- If running on cloud-managed Kubernetes (EKS, GKE, AKS), disable public API endpoints unless absolutely needed.


Example (AWS EKS private endpoint):

aws eks update-cluster-config \
  --resources-vpc-config endpointPublicAccess=false


---

### 5. Audit Logging

Enable API server audit logs to track:

- Who accessed the API

- What resources were modified

- From where and when


--audit-log-path=/var/log/kubernetes/audit.log
--audit-policy-file=/etc/kubernetes/audit-policy.yaml


---

### 6. Admission Controllers

Admission controllers add policy enforcement between authentication and execution.
Examples:

- NodeRestriction → prevents kubelets from modifying other nodes.

- PodSecurity → enforces security contexts on pods.

- NamespaceLifecycle → prevents operations in deleted namespaces.



---

📊 Visual: API Server Security Flow
```mermaid
flowchart TD
    A[User / Service Account] --> B[Authenticate - Certs / Tokens]
    B --> C[Authorize - RBAC]
    C --> D[Admission Controllers]
    D --> E[API Server executes request]
    E --> F[Audit Log & Response]

```
---

📚 References

[Kubernetes API Server Security Overview](https://kubernetes.io/docs/reference/access-authn-authz/controlling-access/)

[Secure Kubernetes API Access – OWASP Guide](https://owasp.org/www-project-kubernetes-security/)

[CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)



---

✅ Key Takeaway:
The Kubernetes API server is your cluster’s control plane gateway — treat it like a fortress gate.
Limit who can reach it, secure how they authenticate, encrypt everything, and log every action.