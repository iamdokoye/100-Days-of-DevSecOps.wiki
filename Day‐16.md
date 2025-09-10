# Day 16: Docker Image Scanning

Containers are widely used in DevOps and cloud-native environments.  
But container images often include **vulnerable packages, outdated dependencies, or misconfigurations** that attackers can exploit.

Today we explore **Docker image scanning** — a core practice in DevSecOps.

---

## 🔑 Why Docker Image Scanning Matters

- Containers bundle OS + dependencies → vulnerable versions can hide inside.  
- Images are often pulled from public registries (not always secure).  
- Vulnerabilities can spread across many apps if not detected.  
- Compliance standards (CIS, NIST, PCI-DSS) require regular image scanning.  

---

## ⚙️ Tools for Docker Image Scanning

Popular open-source and commercial tools:

- **Trivy** (by Aqua Security) → Fast, all-in-one scanner (images, file systems, repos).  
- **Clair** → Static vulnerability analysis for containers.  
- **Anchore/Grype** → Scans for CVEs and misconfigurations.  
- **Snyk** → Developer-focused scanning + remediation advice.  

---

## 🔄 Example: Scanning with Trivy

### 1. Install Trivy
```bash
brew install trivy     # MacOS
sudo apt install trivy # Ubuntu/Debian
````

### 2. Scan a Local Image

```bash
trivy image nginx:latest
```

Example output:

```
nginx:latest (debian 11.7)
==================================
Total: 12 (HIGH: 3, MEDIUM: 5, LOW: 4)

CVE-2023-28466  HIGH  OpenSSL 1.1.1
CVE-2022-37434  MED   zlib 1.2.11
...
```

### 3. Scan During Build

```bash
trivy fs .
```

This scans your **Dockerfile and context** for vulnerabilities.

---

## 🔄 CI/CD Integration Example

**GitHub Actions Workflow:**

```yaml
name: Docker Image Scan

on: [push, pull_request]

jobs:
  trivy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: nginx:latest
          severity: HIGH,CRITICAL
          exit-code: 1
```

This fails the build if **HIGH/CRITICAL CVEs** are found.

---

## 🧩 Best Practices

1. Always scan both **base images** and custom images.
2. Use **minimal base images** (e.g., `alpine`, `distroless`).
3. Automate scans in CI/CD pipelines.
4. Continuously monitor images in registries (ECR, GCR, Docker Hub).
5. Regularly rebuild images to pull patched dependencies.

---

## 📚 Resources

* [[Trivy Quickstart](https://aquasecurity.github.io/trivy/v0.54/getting-started/installation/)](https://aquasecurity.github.io/trivy/v0.54/getting-started/installation/)
* [[Anchore Grype Docs](https://github.com/anchore/grype)](https://github.com/anchore/grype)
* [[Snyk Container Scanning](https://snyk.io/product/container-vulnerability-management/)](https://snyk.io/product/container-vulnerability-management/)
* [[CIS Docker Benchmark](https://www.cisecurity.org/benchmark/docker)](https://www.cisecurity.org/benchmark/docker)

---

## 📊 Visual: Secure Image Workflow

```mermaid
flowchart TD
    A[Dockerfile Created] --> B[Build Image]
    B --> C[Run Trivy/Clair/Grype Scan]
    C --> D{Vulnerabilities Found?}
    D -- Yes --> E[Fix & Rebuild 🚨]
    D -- No --> F[Push to Registry ✅]
```

---

✅ **Key Takeaway:**
**Don’t trust containers blindly.**
Always scan images locally and in CI/CD to prevent known vulnerabilities from shipping into production.

