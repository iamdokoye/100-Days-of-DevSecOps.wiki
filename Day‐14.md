# Integrating IaC Scanning into Pipelines

On Day 12, we looked at **scanning IaC templates locally**.  
On Day 13, we discussed **security baselines in Terraform**.  
Today, we put it all together: **integrating IaC scanning into CI/CD pipelines**.

---

## 🚨 Why Scan IaC in Pipelines?

- **Shift Left**: Detect misconfigurations *before deployment*.
- **Automation**: Ensures every commit/PR is validated, not just manual runs.
- **Consistency**: Standardizes checks across teams.
- **Compliance**: Proves security checks were enforced during delivery.

---

## ⚙️ Tools for IaC Scanning in Pipelines

Commonly used IaC scanning tools:

- **Checkov** → scans Terraform, CloudFormation, Kubernetes, ARM templates.  
- **tfsec** → Terraform-focused security scanner.  
- **Terrascan** → scans for security and compliance violations.  
- **KICS** → open-source IaC vulnerability scanner.  

---

## 🔄 Example: GitHub Actions Workflow

Here’s how to integrate **Checkov** into a GitHub Actions workflow:

```yaml
name: IaC Security Scan

on:
  pull_request:
  push:

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.x'

      - name: Install Checkov
        run: pip install checkov

      - name: Run Checkov on Terraform
        run: checkov -d .
````

This workflow will automatically **fail the build** if critical misconfigurations are found.

---

## 🔄 Example: GitLab CI/CD with `tfsec`

```yaml
stages:
  - validate
  - scan

iac_scan:
  stage: scan
  image: aquasec/tfsec:latest
  script:
    - tfsec .
  allow_failure: false
```

---

## 🧩 Best Practices for IaC Scanning in Pipelines

1. **Fail on critical/high issues** → but allow warnings to pass (to avoid blocking dev flow).
2. **Run scans on every PR** → not just on main branch.
3. **Combine with secret scanning** for extra security.
4. **Generate reports** (SARIF, JSON) for auditing.
5. **Enforce baselines with policies** (OPA, Sentinel) alongside scanners.

---

## 📚 References

* [[Checkov Documentation](https://www.checkov.io/1.Welcome/Quick%20Start.html)](https://www.checkov.io/1.Welcome/Quick%20Start.html)
* [[tfsec GitHub](https://github.com/aquasecurity/tfsec)](https://github.com/aquasecurity/tfsec)
* [[Terrascan Docs](https://runterrascan.io/)](https://runterrascan.io/)
* [[KICS Docs](https://docs.kics.io/)](https://docs.kics.io/)

---

## 📊 Visual: IaC Scanning in CI/CD

```mermaid
flowchart TD
    A[Developer Pushes IaC Code] --> B[Pipeline Triggered]
    B --> C[Checkout Code]
    C --> D[Run IaC Scanners - Checkov, tfsec, Terrascan]
    D --> E{Any Critical Findings?}
    E -- Yes --> F[Fail Pipeline 🚨]
    E -- No --> G[Proceed to Plan & Deploy ✅]
```

---

✅ **Key Takeaway:**
IaC scanning in pipelines = **continuous security enforcement**.
Not just a one-time scan, but an always-on safeguard.