# Day 4: Common DevSecOps Tools Overview  

Welcome to **Day 4** of the 100 Days of DevSecOps journey!  
Today, we’ll dive into some of the most widely used **DevSecOps tools** that help integrate security into the development lifecycle.  

## 🔧 Categories of DevSecOps Tools  

### 1. **Static Application Security Testing (SAST)**  
- Analyzes source code for vulnerabilities before running the app.  
- Common tools:  
  - [SonarQube](https://www.sonarsource.com/products/sonarqube/)  
  - [Checkmarx](https://checkmarx.com/)  
  - [Semgrep](https://semgrep.dev/)  

---

### 2. **Dynamic Application Security Testing (DAST)**  
- Tests applications in a running state to find vulnerabilities during execution.  
- Common tools:  
  - [OWASP ZAP](https://www.zaproxy.org/)  
  - [Burp Suite](https://portswigger.net/burp)  

---

### 3. **Software Composition Analysis (SCA)**  
- Scans open-source dependencies for vulnerabilities and licensing issues.  
- Common tools:  
  - [Snyk](https://snyk.io/)  
  - [Dependabot](https://github.com/dependabot)  
  - [Anchore](https://anchore.com/)  

---

### 4. **Container & Infrastructure Security**  
- Focus on securing Docker images, Kubernetes clusters, and IaC.  
- Common tools:  
  - [Trivy](https://aquasecurity.github.io/trivy/)  
  - [Falco](https://falco.org/)  
  - [Kube-bench](https://github.com/aquasecurity/kube-bench)  

---

### 5. **Continuous Integration / Continuous Deployment (CI/CD) Security**  
- Integrates security into pipelines automatically.  
- Common tools:  
  - [GitHub Advanced Security](https://docs.github.com/en/code-security)  
  - [GitLab Security Scanning](https://docs.gitlab.com/ee/user/application_security/)  
  - [Jenkins Security Plugins](https://plugins.jenkins.io/)  

---

## 💡 Key Takeaway
DevSecOps isn’t about one tool — it’s about **choosing the right mix** to secure your **code, infrastructure, and runtime environment** across the entire lifecycle.  

---

## 📚 Resources  

- [OWASP DevSecOps Guideline](https://owasp.org/www-project-devsecops-guideline/)  
---

## 📊 Visual Overview  

```mermaid
graph TD
    A[DevSecOps Tools] --> B[SAST - Code Scanning]
    A --> C[DAST - Runtime Testing]
    A --> D[SCA - Dependencies]
    A --> E[Container Security]
    A --> F[CI/CD Security]

    B --> B1[SonarQube]
    B --> B2[Semgrep]

    C --> C1[OWASP ZAP]
    C --> C2[Burp Suite]

    D --> D1[Snyk]
    D --> D2[Dependabot]

    E --> E1[Trivy]
    E --> E2[Falco]

    F --> F1[GitHub Security]
    F --> F2[GitLab Scanning]    
