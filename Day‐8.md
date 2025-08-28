
# Day 8: Dependency Scanning

## 📌 Overview

Modern applications rely heavily on **third-party dependencies** (open-source libraries, frameworks, and packages). While they accelerate development, they also introduce potential **security risks** such as:

* Known vulnerabilities (CVEs)
* Outdated packages with no patches
* Malicious dependencies (supply chain attacks)
* Licensing issues

**Dependency Scanning** ensures that all dependencies are checked for known vulnerabilities before deployment. This step is a critical part of **DevSecOps pipelines**.

---

## 🎯 Objectives

* Detect vulnerabilities in open-source dependencies
* Ensure dependencies are up to date
* Prevent usage of packages with critical security flaws
* Automate dependency scanning within CI/CD pipelines

---

## 🛠 Tools for Dependency Scanning

* **OWASP Dependency-Check** – Analyzes project dependencies against the NVD (National Vulnerability Database).
* **Snyk** – Cloud-based scanning for open-source vulnerabilities.
* **Trivy** – Lightweight scanner for dependencies, containers, and IaC.
* **npm audit / yarn audit** – Built-in for Node.js projects.
* **pip-audit** – For Python dependencies.
* **GitHub Dependabot** – Automates updates and patching of vulnerable dependencies.

---

## ⚙️ Example: Integrating Dependency Scanning in CI/CD

### GitHub Actions (Node.js + npm audit)

```yaml
name: Dependency Scan

on:
  push:
    branches: [ "main" ]
  pull_request:

jobs:
  dependency-scan:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: Run npm audit
        run: npm audit --audit-level=high
```

✅ This workflow fails if any dependency with **high severity vulnerabilities** is found.

---

## 🔒 Best Practices

* Integrate dependency scanning into **every pipeline run**.
* Fail builds on **critical/high severity vulnerabilities**.
* Use **lockfiles** (`package-lock.json`, `yarn.lock`, `Pipfile.lock`) to pin dependency versions.
* Enable **Dependabot or Renovate** to automate patches.
* Regularly update dependencies, don’t wait until a breach.

---

## 📚 References

* [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/)
* [Snyk Dependency Scanning](https://snyk.io/product/open-source-security-management/)
* [GitHub Dependabot](https://docs.github.com/en/code-security/dependabot)
---

## 📊 Visual: Dependency Scanning Flow

```mermaid
flowchart TD
    A[Developer pushes code] --> B[CI/CD Pipeline]
    B --> C[Dependency Scanner e.g., npm audit, Snyk, Trivy ]
    C --> D{Vulnerabilities found?}
    D -- Yes --> E[Fail build & notify team]
    D -- No --> F[Proceed to next pipeline stage]
```

---

🔑 **Takeaway**: Dependency scanning is your **first line of defense** against supply chain attacks and vulnerable third-party code.
