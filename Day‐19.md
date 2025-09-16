Here’s the Day 19 content (Wiki + LinkedIn + X posts) for Automating Container Security Checks 👇


---

📄 day-19.md

# Day 19: Automating Container Security Checks

Yesterday (Day 18) we learned **Docker security best practices**.  
Today we go one step further: **Automating container security checks** so every build and deployment automatically validates container security posture.

---

## 🔑 Why Automate Container Security Checks?

- Manual scanning works for demos but not at scale.  
- CI/CD pipelines are the perfect place to enforce checks automatically.  
- Automation ensures **continuous compliance** and **reduces human error**.  
- Scans can block insecure images from reaching production.  

---

## ⚙️ Key Checks to Automate

1. **Image Vulnerability Scanning**  
   - Scan base images and custom images for CVEs.  
   - Tools: **Trivy**, **Grype**, **Anchore**, **Snyk**.

2. **Secrets Scanning in Containers**  
   - Detect accidental secrets baked into images.  
   - Tools: **Gitleaks**, **TruffleHog**.

3. **Container Configuration Checks**  
   - Validate Dockerfiles against security best practices (no root user, minimal packages, correct permissions).  
   - Tools: **Docker Bench for Security**, **Hadolint**.

4. **Registry Scanning**  
   - Enable scanning at the registry level (AWS ECR, GCP Artifact Registry, GitHub Container Registry).

5. **Policy Enforcement**  
   - Use admission controllers (Kubernetes) or policy-as-code (OPA/Gatekeeper) to prevent insecure containers from running.

---

## 🔄 Example: GitHub Actions Workflow with Trivy + Hadolint

```yaml
name: Container Security Checks

on: [push, pull_request]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:latest
          severity: HIGH,CRITICAL
          exit-code: 1

      - name: Lint Dockerfile with Hadolint
        uses: hadolint/hadolint-action@master
        with:
          dockerfile: Dockerfile

✅ This workflow:

Scans the image for CVEs (Trivy)

Lints the Dockerfile for insecure patterns (Hadolint)

Fails pipeline on HIGH/CRITICAL findings



---

🛡️ Best Practices

Run scans on every commit and PR.

Fail builds for critical vulnerabilities; warn for lower severities.

Automate alerts to Slack or email for security findings.

Combine image scanning + configuration linting + secrets scanning for complete coverage.



---

📚 Resources

[Trivy GitHub Action](https://github.com/aquasecurity/trivy-action)

[Hadolint – Dockerfile Linter](https://github.com/hadolint/hadolint)

[Anchore Enterprise](https://anchore.com/)

[Docker Bench for Security](https://github.com/docker/docker-bench-security)



---

📊 Visual: Automated Container Security Flow

flowchart TD
    A[Developer Pushes Code] --> B[Build Docker Image]
    B --> C[Run Image Scanner (Trivy/Grype)]
    B --> D[Lint Dockerfile (Hadolint)]
    C --> E{Critical Issues?}
    D --> E
    E -- Yes --> F[Fail Pipeline 🚨 Notify Team]
    E -- No --> G[Push Secure Image to Registry ✅]


---

✅ Key Takeaway:
Automating container security checks transforms one-off scans into continuous, enforced security.
This makes security part of the pipeline, not an afterthought.

---

## 🔗 LinkedIn Post  

🚀 **Day 19 of #100DaysOfDevSecOps – Automating Container Security Checks**  

Running scans manually is good for learning, but at scale it’s not enough.  
Today I learned how to **automate container security checks in CI/CD pipelines** so every build is validated automatically.  

🔑 **Key checks I automated:**  
- **Image Vulnerability Scanning** (Trivy, Grype, Snyk)  
- **Dockerfile Linting** (Hadolint, Docker Bench for Security)  
- **Secrets Scanning** (Gitleaks, TruffleHog)  
- **Registry Scanning** (ECR, Artifact Registry, GitHub Container Registry)  

✅ **Workflow Example:**  
1️⃣ Build Docker image  
2️⃣ Run **Trivy** to scan for CVEs (fail on HIGH/CRITICAL)  
3️⃣ Lint **Dockerfile** with Hadolint to catch insecure patterns  
4️⃣ Push only secure images to the registry  

💡 Why this matters:  
Automating container security checks = **continuous enforcement**.  
It eliminates human error, speeds up compliance, and stops insecure images before they’re deployed.  

👉 Question for you:  
Do you run container security checks automatically in your pipeline, or only do ad hoc scans?  

#DevSecOps #Docker #ContainerSecurity #CICD #100DaysOfDevSecOps #CloudSecurity #DevOps  

---

## 🐦 X Post  

Day 19 of #100DaysOfDevSecOps 🚀  

Manual scans ≠ scalable.  
Today I automated container security checks in CI/CD:  

🔍 Trivy for image CVEs  
🔍 Hadolint for Dockerfile linting  
🔍 Secrets scanning  
🔍 Fail pipeline on HIGH/CRITICAL  

Security as code → security by default ✅  

#DevSecOps #Docker #CICD #ContainerSecurity  

---

Would you like me to also prepare a **mini GitHub repo template** (Dockerfile + GitHub Actions workflow) showing Trivy + Hadolint + Gitleaks all running automatically? (It’s a great asset to share alongside Day 19.)