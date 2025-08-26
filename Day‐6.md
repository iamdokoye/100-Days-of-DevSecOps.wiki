
# Day 6: Secure Code Checkout & Validation

Today’s focus is on **secure code checkout and validation**.  
This step is critical in DevSecOps because the code you pull from a repository (internal or external) can be a potential **attack vector** if not validated properly.  

---

## 🔑 Why It Matters
- Supply chain attacks are on the rise (e.g., SolarWinds, Codecov).
- Malicious code can be injected into dependencies or repos.
- Developers often clone public repositories without verification.
- Secure validation ensures **integrity, authenticity, and compliance**.

---

## ⚙️ Secure Code Checkout Practices

### 1. Use HTTPS or SSH for Git
- Always prefer **SSH keys** or **personal access tokens** over plain HTTPS with username/password.
- Rotate keys periodically.

```bash
# Example: Cloning using SSH
git clone git@github.com:your-org/secure-repo.git
````

---

### 2. Verify Commit Signatures

Enforce **GPG-signed commits** for contributors.
This ensures authenticity (the commit comes from a trusted developer).

```bash
# Verify commit signatures
git log --show-signature
```

---

### 3. Pin Dependencies

* Use lockfiles (`package-lock.json`, `Pipfile.lock`, `go.sum`) to ensure reproducibility.
* Avoid installing packages directly from `latest`.

---

### 4. Run Automated Code Validation

Integrate validation steps in **CI/CD**:

* **Static Analysis (SAST):** Scan code for vulnerabilities.
  *Examples: SonarQube, Semgrep, Bandit.*

* **Dependency Scanning (SCA):** Check for known vulnerabilities.
  *Examples: Trivy, Snyk, OWASP Dependency-Check.*

* **Secrets Scanning:** Prevent committing credentials.
  *Examples: Gitleaks, TruffleHog.*

---

## 🔄 Example GitHub Actions Workflow

```yaml
name: Secure Code Validation

on: [push, pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Verify Commit Signature
        run: git log --show-signature -1

      - name: Run Gitleaks (Secrets Scan)
        uses: zricethezav/gitleaks-action@v2

      - name: Run Trivy (Dependency Scan)
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: fs
          ignore-unfixed: true
          exit-code: 1
```

---

## 📚 Learning Resources

* [GitHub Docs: About commit signature verification](https://docs.github.com/en/authentication/managing-commit-signature-verification)
* [DevSecOps Best Practices](https://www.wiz.io/academy/devsecops-best-practices)


