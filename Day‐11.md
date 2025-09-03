# Day 11: Risks in Infrastructure as Code (IaC)

Infrastructure as Code (IaC) has transformed how we build and manage infrastructure — enabling automation, consistency, and speed.  
But just like application code, **IaC introduces security risks** if not handled carefully. Today, let’s explore the **common risks in IaC** and why DevSecOps must address them early.

---

## ⚠️ Common Risks in IaC

1. **Misconfigurations**
   - Default open ports in security groups (e.g., allowing `0.0.0.0/0` for SSH).
   - Over-permissive IAM roles or service accounts.
   - Publicly accessible storage buckets (S3, Blob, etc.).

2. **Hardcoded Secrets**
   - Credentials, tokens, or API keys stored directly in Terraform, Ansible, or CloudFormation templates.
   - Increases risk of accidental exposure via repos.

3. **Lack of Version Control / Code Review**
   - Direct changes to cloud infra outside IaC (manual clicks in console).
   - No peer review on IaC PRs means vulnerabilities slip through.

4. **Drift Between Code & Reality**
   - Infrastructure manually modified after deployment → IaC repo no longer reflects the real state.
   - Creates blind spots for auditing and security.

5. **Unscanned Third-Party Modules**
   - Using Terraform or Helm charts from the internet without validation can bring in misconfigs or malicious code.

6. **Excessive Privileges**
   - Assigning `AdministratorAccess` to IaC-created roles for convenience.
   - Violates **least privilege principle**.

---

## 🛡️ Mitigation Strategies

- Use **IaC security scanners** (e.g., [Checkov](https://www.checkov.io/), [tfsec](https://aquasecurity.github.io/tfsec/), [Terrascan](https://runterrascan.io/)).
- Enforce **code reviews** and Git workflows for all IaC changes.
- Apply **policy-as-code** tools (e.g., [OPA](https://www.openpolicyagent.org/), Terraform Sentinel) to enforce compliance.
- Secure secrets with **Vault, AWS Secrets Manager, or SOPS** — never hardcode them.
- Regularly run **drift detection** (Terraform plan, driftctl, cloud security posture mgmt tools).
- Validate **third-party modules** before adoption.

---

## 📚 Resources

- [OWASP – IaC Security CheatSheet](https://cheatsheetseries.owasp.org/cheatsheets/Infrastructure_as_Code_Security_Cheat_Sheet.html)
- [Spacelift – Iac Security: 10 Best Practices](https://spacelift.io/blog/infrastructure-as-code-iac-security)
- [Synk – Top 5 Concerns for IaC Security](https://snyk.io/blog/top-5-security-concerns-iac/)