
# Day 27: Software Bill of Materials (SBOM)

In traditional manufacturing, every product comes with a parts list — a bill of materials.  
In software, the same concept applies: a **Software Bill of Materials (SBOM)** is the “ingredients list” of every dependency, library, and component inside your application.

SBOMs are essential for **supply chain transparency** and are quickly becoming a **non-negotiable security requirement** across industries.

---

## 🔍 What Is an SBOM?

An **SBOM (Software Bill of Materials)** is a structured inventory that lists:
- All components and dependencies (open-source and proprietary)
- Versions and origins of each component
- Licenses and relationships between components

Think of it as an **X-ray of your software stack** — revealing what’s inside, where it came from, and what vulnerabilities it might contain.

---

## 📦 Why SBOMs Matter

- 🔐 **Transparency** — Know exactly what’s in your software before shipping it.  
- ⚠️ **Vulnerability Management** — Identify and patch vulnerable libraries faster.  
- 🧾 **Compliance** — Increasingly required by government and enterprise contracts (e.g., U.S. Executive Order 14028).  
- 📈 **Supply Chain Security** — Helps detect malicious or unauthorized components in your build.  
- 🤝 **Trust** — Provides auditable proof of what’s running in your environment.

---

## 🧩 Example: SBOM Formats

| Format | Description | Tooling |
|---------|--------------|----------|
| **SPDX** | Standard by the Linux Foundation for sharing software component metadata | `spdx-sbom-generator`, `Syft` |
| **CycloneDX** | Lightweight, security-focused SBOM format by OWASP | `cyclonedx-bom`, `Grype` |
| **SWID** | Software Identification Tag (used in enterprise environments) | Vendor-driven tools |

---

## ⚙️ How to Generate an SBOM

You can easily generate an SBOM using open-source tools:

## Example 1: Using **Syft**
```bash
# Install Syft
brew install syft

# Generate an SBOM for a Docker image
syft myapp:latest -o cyclonedx-json > sbom.json
```

## Example 2: Using Trivy
```
trivy image --format cyclonedx --output sbom.json myapp:latest
```

## Example 3: Using Docker SBOM Plugin (v23+)
```
docker sbom myapp:latest
```

✅ Each command outputs a complete list of dependencies, versions, and licenses — in a machine-readable format.

### 🧠 How SBOMs Improve DevSecOps Pipelines

- Integrate SBOM generation during CI/CD builds.

- Store SBOMs in artifact repositories (e.g., GitHub Releases, Harbor).

- Automate SBOM diffing — detect new components between versions.

- Use SBOMs for incident response — instantly identify vulnerable packages after CVE disclosures.

### 🧩 Example CI/CD Step (GitHub Actions)
```
name: Generate SBOM
on: [push]
jobs:
  sbom:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Generate SBOM with Syft
        run: |
          curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh
          ./syft . -o cyclonedx-json > sbom.json
      - name: Upload SBOM as artifact
        uses: actions/upload-artifact@v3
        with:
          name: sbom
          path: sbom.json
```

### 📊 Visual: SBOM in the DevSecOps Pipeline
```mermaid
graph LR
    A[Source Code] --> B[Build Process]
    B --> C[Generate SBOM (Syft/Trivy)]
    C --> D[Store in Artifact Registry]
    D --> E[Monitor for CVEs]
    E --> F[Deploy Securely]
```

### ✅ Key Takeaway:
SBOMs bring visibility and accountability to software development.
In DevSecOps, they’re not just compliance checkboxes — they’re essential for detecting risks before attackers do.