# Day 26: Understanding Supply Chain Attacks

Modern software isn’t built in isolation — it’s assembled.  
From open-source libraries and CI/CD tools to container registries and infrastructure code, every component in the pipeline becomes a potential attack vector.  

That’s why **supply chain attacks** are one of the most dangerous (and fastest-growing) threats in DevSecOps.

---

## 🔍 What Is a Supply Chain Attack?

A **software supply chain attack** occurs when attackers compromise a trusted component or process in the development or deployment pipeline — injecting malicious code *before* it even reaches production.

Instead of attacking your system directly, adversaries attack your dependencies.

### 🧨 Common Examples
- **Dependency hijacking** → Attackers publish malicious packages with similar names (e.g., `event-stream` NPM attack).  
- **CI/CD pipeline compromise** → Infiltrating build servers or credentials to alter artifacts.  
- **Malicious container images** → Backdoored base images or public Docker Hub images.  
- **Third-party service compromise** → Attacks on trusted vendors like SolarWinds or Codecov.

---

## 🧱 Anatomy of a Supply Chain Attack

```mermaid
flowchart TD
    A[Developer downloads dependency] --> B[Malicious package injected]
    B --> C[Build pipeline compiles code]
    C --> D[Malware embedded in artifact]
    D --> E[Application deployed to production]
    E --> F[Data exfiltration or remote access enabled]
```

<p>In this chain, the attacker never touches your cluster directly — they infiltrate <strong>what you trust most</strong>: your supply pipeline.</p>
<hr>
<h2>⚙️ Attack Vectors</h2>

Vector | Description | Example
-- | -- | --
Dependencies | Compromised NPM/PyPI package | event-stream, ctx
CI/CD Pipelines | Altered build scripts or runners | Codecov (2021)
Containers | Backdoored base images or registries | typosquatted Docker images
Infrastructure as Code | Malicious Terraform module | Compromised Git repo
Third-party APIs | Exploited integrations or tokens | CI service breaches


<hr>
<h2>🧠 How to Mitigate Supply Chain Attacks</h2>
<ol>
<li>
<p><strong>Verify Dependencies</strong></p>
<ul>
<li>
<p>Use tools like <code inline="">npm audit</code>, <code inline="">pip-audit</code>, or <code inline="">trivy fs</code> to check vulnerabilities.</p>
</li>
<li>
<p>Pin versions using lockfiles (<code inline="">package-lock.json</code>, <code inline="">go.sum</code>, etc.).</p>
</li>
</ul>
</li>
<li>
<p><strong>Implement Code Signing</strong></p>
<ul>
<li>
<p>Use <strong>GPG-signed commits</strong> and <strong>Sigstore/Cosign</strong> for container image signing.</p>
</li>
</ul>
</li>
<li>
<p><strong>Secure Your CI/CD</strong></p>
<ul>
<li>
<p>Restrict access to runners and build secrets.</p>
</li>
<li>
<p>Run <strong>SAST</strong>, <strong>SCA</strong>, and <strong>secrets scanning</strong> at every stage.</p>
</li>
<li>
<p>Store secrets in vaults (e.g., HashiCorp Vault, AWS Secrets Manager).</p>
</li>
</ul>
</li>
<li>
<p><strong>Scan Containers &amp; Artifacts</strong></p>
<ul>
<li>
<p>Integrate <strong>Trivy</strong>, <strong>Grype</strong>, or <strong>Anchore</strong> to scan images before deployment.</p>
</li>
</ul>
</li>
<li>
<p><strong>Monitor Dependencies</strong></p>
<ul>
<li>
<p>Use <strong>DependencyTrack</strong>, <strong>Snyk</strong>, or <strong>OSS Review Toolkit</strong> to monitor new vulnerabilities post-deployment.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>📚 Real-World Case Studies</h2>
<ul>
<li>
<p><strong>SolarWinds (2020)</strong> → Attackers inserted a backdoor (Sunburst) into signed updates, impacting 18,000+ organizations.</p>
</li>
<li>
<p><strong>Codecov (2021)</strong> → Compromised CI script exfiltrated environment variables, tokens, and credentials.</p>
</li>
<li>
<p><strong>event-stream NPM (2018)</strong> → A maintainer’s package was hijacked to steal Bitcoin wallet keys.</p>
</li>
</ul>
<hr>
<h2>🧩 DevSecOps Best Practices for Prevention</h2>
<ul>
<li>
<p>Treat your <strong>build pipeline as production infrastructure</strong> — lock it down.</p>
</li>
<li>
<p>Use <strong>immutable, verified build images</strong>.</p>
</li>
<li>
<p>Implement <strong>RBAC and least privilege</strong> for all automation accounts.</p>
</li>
<li>
<p>Continuously <strong>monitor dependencies</strong> and alert on changes.</p>
</li>
<li>
<p>Use <strong>provenance frameworks</strong> like <a href="https://slsa.dev/">SLSA</a> (Supply chain Levels for Software Artifacts).</p>
</li>
</ul>
<hr>
<h2>📊 Visual: Layers of Supply Chain Defense</h2>
```mermaid
graph TD
    A[Code Repository] --&gt; B[Dependency Scanning]
    B --> C[CI/CD Pipeline Security]
    C --> D[Image Scanning &amp; Signing]
    D --> E[Runtime Monitoring]
    E --> F[Incident Response]
```

<hr>
<h2>📚 References</h2>
<ul>
<li>
<p><a href="https://owasp.org/www-community/attacks/Software_Supply_Chain_Attacks">OWASP: Software Supply Chain Security</a></p>
</li>
<li>
<p><a href="https://slsa.dev/">SLSA.dev – Supply Chain Levels for Software Artifacts</a></p>
</li>
<li>
<p><a href="https://docs.sigstore.dev/">Sigstore / Cosign Documentation</a></p>
</li>
<li>
<p><a href="https://aquasecurity.github.io/trivy/">Trivy Documentation</a></p>
</li>
</ul>
<hr>
<p>✅ <strong>Key Takeaway:</strong><br>
Supply chain attacks exploit <em>trust</em>.<br>
Every dependency, image, and CI step must be verified and monitored — because security doesn’t end with your code; it starts with your <strong>supply</strong>.</p>