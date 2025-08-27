# Day 7: Secrets Management in Pipelines

Today’s focus is on secrets management in pipelines.
Secrets (like API keys, database credentials, SSH keys, and tokens) are high-value targets for attackers. If leaked, they can give direct access to sensitive systems.

In DevSecOps, securing secrets in CI/CD pipelines is non-negotiable.


---

## 🔑 Why It Matters

Hardcoded secrets in repos → credential leaks (e.g., Uber 2016 breach from GitHub).

Exposed secrets in build logs → supply chain risks.

Sharing secrets in plaintext → privilege escalation opportunities.

Proper secrets management = confidentiality + integrity + compliance.



---

## ⚙️ Best Practices for Secrets Management

### 1. Never Hardcode Secrets

❌ Bad practice:

env:
  DB_PASSWORD: "SuperSecret123"

✅ Good practice:
Use environment variables or a secrets manager.


---

### 2. Use a Centralized Secrets Manager

HashiCorp Vault

AWS Secrets Manager

Azure Key Vault

GCP Secret Manager


This ensures rotation, auditing, and fine-grained access control.


---

### 3. Use Encrypted Secrets in CI/CD

For GitHub Actions, GitLab CI, or Jenkins:

Store secrets in the platform’s secrets vault.

Never echo secrets in logs.

Rotate them regularly.


#### Example: GitHub Actions
name: Deploy App
on: [push]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Use secret in pipeline
        run: echo "Connecting to DB..."
        env:
          DB_PASSWORD: ${{ secrets.DB_PASSWORD }}


---

### 4. Limit Secret Exposure

Use least privilege principle.

Restrict secrets to only jobs/stages that need them.

Mask secrets in logs (***).



---

### 5. Automate Secret Rotation

Rotate API keys, tokens, and passwords frequently.

Automate rotation with tools like Vault or cloud-native secret managers.



---

### 6. Scan for Leaked Secrets

Use automated tools to prevent secrets from being pushed to repos:

Gitleaks

TruffleHog

GitGuardian


## Example: Scan repo for secrets
gitleaks detect --source . --redact


---

🔄 Example Secure Pipeline with Secrets

name: Secure Pipeline

on: [push, pull_request]

jobs:
  secure-build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Run Secret Scan
        uses: zricethezav/gitleaks-action@v2

      - name: Connect to Database
        run: psql -h db.example.com -U admin -d app_db
        env:
          DB_PASSWORD: ${{ secrets.DB_PASSWORD }}

      - name: Deploy with Token
        run: ./deploy.sh
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}


---

📚 Learning Resources

[OWASP Secrets Management Guidelines](https://owasp.org/)

[HashiCorp Vault Documentation](https://www.vaultproject.io/docs)

[GitHub Actions: Encrypted Secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets)

[Gitleaks](https://github.com/gitleaks/gitleaks)



---
 
## 📊 Visual: Secrets Management Flow

```mermaid
flowchart TD
    A[Developer writes code] --> B[Push to repo]
    B --> C[Secrets stored in manager]
    C --> D[Pipeline fetches secrets securely]
    D --> E[Secrets injected at runtime only]
    E --> F[Build + Deploy without leaks]
    F --> G[Logs scrubbed of secrets]

