# Day 24: Pod Security Standards (PSS) in Kubernetes

Pods are the smallest deployable units in Kubernetes — and by default, they can do *a lot*:  
run as root, mount host volumes, access the host network, and even modify kernel parameters.

That flexibility is great for development but dangerous in production.  
That’s why Kubernetes introduced **Pod Security Standards (PSS)** — built-in policies that define *how securely* a pod is allowed to run.

---

## 🔑 What Are Pod Security Standards?

**Pod Security Standards (PSS)** define **three levels of security** that cluster admins can enforce on Pods using Kubernetes’ **Pod Security Admission (PSA)** mechanism.

The goal: provide a **graduated model** that balances flexibility during development and safety in production.

| Level | Description | Use Case |
|--------|--------------|----------|
| **Privileged** | Unrestricted – allows everything (root access, host mounts, etc.) | For trusted system components or local dev |
| **Baseline** | Prevents known privilege escalations (no host namespaces, no privileged containers) | For most workloads during testing/staging |
| **Restricted** | Enforces strict security (non-root, limited capabilities, no privilege escalation) | For production workloads and zero-trust environments |

---

## ⚙️ How Pod Security Standards Work

Instead of using deprecated PodSecurityPolicies (PSP), Kubernetes now relies on **Pod Security Admission** — a built-in admission controller that validates pod configurations against the PSS levels.

You can enforce these standards at the **namespace level** by labeling namespaces with one of the PSS levels.

---

### 🧩 Example: Enforcing Restricted Policy in a Namespace

```bash
kubectl label namespace production \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=v1.27
```
<p>✅ This enforces the <strong>Restricted</strong> policy for all pods in the <code inline="">production</code> namespace.</p>
<p>You can also set different modes:</p>
<ul>
<li>
<p><code inline="">enforce</code> → blocks non-compliant pods.</p>
</li>
<li>
<p><code inline="">audit</code> → logs a warning but still allows the pod.</p>
</li>
<li>
<p><code inline="">warn</code> → displays a warning to the user without blocking.</p>
</li>
</ul>
<p>Example with multiple modes:</p>
<pre><code class="language-bash">kubectl label namespace staging \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/warn=restricted
</code></pre>
<hr>
<h2>🧠 What Each Level Enforces</h2>

Control | Privileged | Baseline | Restricted
-- | -- | -- | --
Run as non-root | ❌ | ⚠️ | ✅
Privileged containers | ✅ | ❌ | ❌
Host network / PID | ✅ | ❌ | ❌
Allow hostPath volumes | ✅ | ⚠️ | ❌
Seccomp profile required | ❌ | ⚠️ | ✅
Capabilities dropped | ❌ | ⚠️ | ✅


<p>✅ = enforced / required<br>
⚠️ = allowed with limitations<br>
❌ = not allowed</p>
<hr>
<h2>📊 Visual: Pod Security Flow</h2>

```mermaid
flowchart TD
    A[Developer creates Pod] --> B[Pod Security Admission Controller]
    B --> C{Complies with Namespace Policy?}
    C -- No --> D[Rejected or Warned 🚫]
    C -- Yes --> E[Pod Deployed Securely ✅]

```
<hr>
<h2>🛡️ Best Practices</h2>
<ul>
<li>
<p>Enforce <strong>Restricted</strong> mode for production workloads.</p>
</li>
<li>
<p>Use <strong>Baseline</strong> for dev and staging environments.</p>
</li>
<li>
<p>Combine PSS with <strong>RBAC</strong> and <strong>Network Policies</strong> for full-stack security.</p>
</li>
<li>
<p>Regularly audit namespaces to ensure correct labeling.</p>
</li>
<li>
<p>Use <code inline="">kubectl get ns --show-labels</code> to confirm applied standards.</p>
</li>
</ul>
<hr>
<h2>📚 References</h2>
<ul>
<li>
<p><a href="https://kubernetes.io/docs/concepts/security/pod-security-standards/">Pod Security Standards – Kubernetes Docs</a></p>
</li>
<li>
<p><a href="https://kubernetes.io/docs/concepts/security/pod-security-admission/">Pod Security Admission Controller</a></p>
</li>
<li>
<p><a href="https://www.cisecurity.org/benchmark/kubernetes">CIS Kubernetes Benchmark – Pod Security Controls</a></p>
</li>
</ul>
<hr>
<p>✅ <strong>Key Takeaway:</strong><br>
Pod Security Standards bring <strong>policy-driven security to the pod level</strong> — helping you enforce consistent, predictable, and compliant workloads across all namespaces.</p>
