
# Day 12: Scanning IaC Templates

Yesterday, we looked at the **risks in Infrastructure as Code (IaC)**.  
Today, we take the next step: **scanning IaC templates for misconfigurations and security issues** before they reach production.

---

## 🔍 Why Scan IaC Templates?

IaC templates (Terraform, CloudFormation, Kubernetes YAML, Ansible) are just **code**.  
That means they can be analyzed with **static analysis tools** (similar to SAST).  
By scanning early, you catch:

- Open ports in cloud security groups
- Publicly exposed storage buckets
- Over-permissive IAM roles
- Hardcoded secrets
- Non-compliant resources (e.g., missing encryption, no logging enabled)

---

## 🛠️ Popular IaC Scanning Tools

- **[Checkov](https://www.checkov.io/):** Policy-as-code scanner for Terraform, CFN, K8s, ARM.  
- **[tfsec](https://aquasecurity.github.io/tfsec/):** Static analysis for Terraform.  
- **[Terrascan](https://runterrascan.io/):** Scans Terraform, Helm, K8s, ARM, CFN templates.  
- **[kics](https://kics.io/):** IaC scanning across multiple platforms.  
- **Cloud-Native Scanners**: AWS Config, Azure Policy, GCP Config Validator.  

---

## ⚙️ Example: Scanning Terraform with Checkov

```bash
# Install Checkov (Python package)
pip install checkov

# Scan Terraform files in current directory
checkov -d .
````

✅ Sample output will flag misconfigured security groups, missing encryption, etc.

---

## ⚙️ Example: GitHub Actions Integration

```yaml
name: IaC Security Scan

on:
  pull_request:
    paths:
      - 'terraform/**'

jobs:
  iac-scan:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run Checkov
        uses: bridgecrewio/checkov-action@master
        with:
          directory: terraform
```

This ensures **IaC scanning runs automatically on every pull request**.

---

## 📚 References

* [[Checkov Documentation](https://www.checkov.io/5.Policy%20Index/all-policies.html)](https://www.checkov.io/5.Policy%20Index/all-policies.html)
* [[tfsec – Terraform Security Scanner](https://aquasecurity.github.io/tfsec/)](https://aquasecurity.github.io/tfsec/)
* [[Terrascan – IaC Security](https://runterrascan.io/)](https://runterrascan.io/)
* [[KICS – Keeping Infrastructure as Code Secure](https://kics.io/)](https://kics.io/)

---

## 📊 Visual: IaC Scanning Flow

```mermaid
flowchart TD
    A[Developer writes IaC template] --> B[IaC Scanning Tool]
    B --> C{Misconfigurations?}
    C -- Yes --> D[Fail pipeline & notify team]
    C -- No --> E[Proceed to deployment]
```

---

✅ **Key Takeaway:**
IaC scanning makes misconfigurations **visible before deployment**. Combine it with policy enforcement for a robust DevSecOps pipeline.

