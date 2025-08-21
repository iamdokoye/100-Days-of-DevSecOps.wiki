# Day 3: Security Integration in CI/CD Pipelines  

Security isn’t something that should be “bolted on” after code is deployed. In DevSecOps, security is **integrated into the CI/CD pipeline itself** — making it part of the development workflow, not an afterthought.  

---

## 🔑 Key Concepts  

1. **Shift Left Security**  
   - Security checks happen early in the development cycle, starting from code commits.  
   - The earlier issues are detected, the cheaper and easier they are to fix.  

2. **Security Gates in CI/CD**  
   - Each stage of the pipeline (build, test, deploy) includes security checks.  
   - Pipelines may fail if vulnerabilities or misconfigurations are found.  

3. **Types of Security Scans**  
   - **SAST (Static Application Security Testing):** Analyzes source code for vulnerabilities before compilation.  
   - **DAST (Dynamic Application Security Testing):** Tests running applications for runtime issues (e.g., SQL injection).  
   - **SCA (Software Composition Analysis):** Identifies vulnerable third-party dependencies.  
   - **Secrets Scanning:** Detects hardcoded credentials, API keys, and tokens in code.  

4. **Container & Infrastructure Scanning**  
   - Scan Docker images and IaC templates (Terraform, Ansible, Helm charts) for misconfigurations.  
   - Examples: Trivy, Checkov, kube-bench.  

5. **Automated Enforcement**  
   - Policies (e.g., “no critical vulnerabilities allowed”) can be enforced automatically.  
   - Security-as-Code ensures repeatability and consistency.  

---

## 🛠 Example CI/CD Workflow with Security  

1. **Code Commit** → Run **SAST** + **Secrets Scanning**.  
2. **Build Stage** → Run **SCA** on dependencies.  
3. **Container Build** → Scan images with **Trivy**.  
4. **Test Stage** → Run **DAST** on deployed app.  
5. **Deployment Stage** → Enforce **IaC Security Checks**.  

If any step fails (e.g., critical vulnerability found), deployment is blocked until resolved.  

---

## 📚 Resources  

- [OWASP CI/CD Security Guidelines](https://cheatsheetseries.owasp.org/cheatsheets/CI_CD_Security_Cheat_Sheet.html)  
- [GitHub Advanced Security](https://docs.github.com/en/code-security)  

---

## ✅ Takeaway  

DevSecOps is not about slowing down releases with endless checks — it’s about embedding **automated, scalable, and consistent security** into the pipeline so teams can deliver **secure software at speed**.  
