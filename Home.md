# 🛡️ 100 Days of DevOps + DevSecOps Challenge

Welcome to my **100 Days of DevOps + DevSecOps Challenge**!  
For the next 20 weeks, I’ll be sharing my daily progress here and on [LinkedIn](#) & [X (Twitter)](#).  
I’ll be learning **DevOps** fundamentals while layering in **DevSecOps** practices for securing the software delivery lifecycle.

If you're interested in only DevOps, click [here](DevOps-Only).

---

## 📢 Disclaimer
Some lessons in this challenge are **strictly DevSecOps-focused** and may not be essential if your goal is purely DevOps.  
These topics are marked *(DevSecOps)* in the outline.

---

## 📅 Weekly Roadmap

| Week | Focus Area |
|------|------------|
| [Week 1](#week-1--foundations--cicd-basics)  | Foundations & CI/CD Basics |
| [Week 2](#week-2--securing-cicd-pipelines)  | Securing CI/CD Pipelines *(DevSecOps)* |
| [Week 3](#week-3--git--version-control-best-practices)  | Git & Version Control Best Practices |
| [Week 4](#week-4--infrastructure-as-code-iac-basics)  | Infrastructure as Code (IaC) Basics |
| [Week 5](#week-5--advanced-iac--policy-as-code)  | Advanced IaC & Policy as Code *(DevSecOps)* |
| [Week 6](#week-6--containers--docker-basics)  | Containers & Docker Basics |
| [Week 7](#week-7--container-orchestration-with-kubernetes)  | Kubernetes Basics |
| [Week 8](#week-8--kubernetes-workflows--hardening)  | Kubernetes Workflows & Hardening *(DevSecOps)* |
| [Week 9](#week-9--networking--load-balancing)  | Networking & Load Balancing |
| [Week 10](#week-10--cloud-platforms-aws-focus)  | Cloud Platforms (AWS) |
| [Week 11](#week-11--cloud-security)  | Cloud Security *(DevSecOps)* |
| [Week 12](#week-12--monitoring--observability)  | Monitoring & Observability |
| [Week 13](#week-13--cicd-advanced-workflows)  | Advanced CI/CD Workflows |
| [Week 14](#week-14--gitops)  | GitOps |
| [Week 15](#week-15--static--dynamic-analysis)  | Static & Dynamic Analysis *(DevSecOps)* |
| [Week 16](#week-16--vulnerability-management)  | Vulnerability Management *(DevSecOps)* |
| [Week 17](#week-17--compliance--governance)  | Compliance & Governance *(DevSecOps)* |
| [Week 18](#week-18--incident-response)  | Incident Response *(DevSecOps)* |
| [Week 19](#week-19--threat-modeling--attack-surface-reduction)  | Threat Modeling *(DevSecOps)* |
| [Week 20](#week-20--supply-chain-security--final-wrap-up)  | Supply Chain Security *(DevSecOps)* |

---

## 📂 Detailed Breakdown

### Week 1 – Foundations & CI/CD Basics
- **Mon**: What is DevOps & DevSecOps — similarities & differences  
- **Tue**: Setting up your first CI/CD pipeline (GitHub Actions / GitLab CI)  
- **Wed**: Environment variables & secret handling (basic)  
- **Thu**: Adding tests to pipelines (unit & integration)  
- **Fri**: 🚧 *Mini Project*: Deploy a basic app using CI/CD  

### Week 2 – Securing CI/CD Pipelines
- **Mon**: Secure pipeline architecture *(DevSecOps)*  
- **Tue**: Secret scanning tools (Gitleaks, TruffleHog) *(DevSecOps)*  
- **Wed**: Role-based permissions in CI/CD tools *(DevSecOps)*  
- **Thu**: Vulnerability scanning in pipelines *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Harden the CI/CD pipeline from Week 1  

### Week 3 – Git & Version Control Best Practices
- **Mon**: Git branching strategies (Git Flow, trunk-based)  
- **Tue**: Commit message conventions & changelogs  
- **Wed**: Code review workflows in teams  
- **Thu**: Protecting branches & signed commits *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Secure collaborative Git repo setup  

### Week 4 – Infrastructure as Code (IaC) Basics
- **Mon**: Terraform basics – creating resources  
- **Tue**: Organizing Terraform projects (modules, workspaces)  
- **Wed**: IaC version control best practices  
- **Thu**: Scanning IaC for security flaws (tfsec, checkov) *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Deploy & secure a small cloud environment  

### Week 5 – Advanced IaC & Policy as Code
- **Mon**: Automating Terraform deployments in CI/CD  
- **Tue**: Remote state management & locking  
- **Wed**: Reusable modules & templates  
- **Thu**: Policy as Code with Sentinel & OPA *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Terraform project with enforced security policies  

### Week 6 – Containers & Docker Basics
- **Mon**: Docker architecture & commands  
- **Tue**: Writing efficient Dockerfiles  
- **Wed**: Multi-stage builds & reducing image size  
- **Thu**: Scanning & signing images (Trivy, Cosign) *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Build & secure a containerized app  

### Week 7 – Container Orchestration with Kubernetes
- **Mon**: Kubernetes architecture & core components  
- **Tue**: Deploying applications on Kubernetes  
- **Wed**: Kubernetes networking basics  
- **Thu**: RBAC & network policies for security *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Deploy & secure a Kubernetes workload  

### Week 8 – Kubernetes Workflows & Hardening
- **Mon**: Scaling & self-healing workloads  
- **Tue**: ConfigMaps & Secrets management  
- **Wed**: Security Contexts & Pod Security Admission *(DevSecOps)*  
- **Thu**: Auditing & logging in Kubernetes *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Harden a multi-service K8s deployment  

### Week 9 – Networking & Load Balancing
- **Mon**: Networking basics for DevOps engineers  
- **Tue**: Load balancing with NGINX & HAProxy  
- **Wed**: Ingress controllers in Kubernetes  
- **Thu**: Securing ingress with TLS & cert-manager *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Secure ingress setup in K8s  

### Week 10 – Cloud Platforms (AWS Focus)
- **Mon**: AWS core services (EC2, S3, IAM, RDS)  
- **Tue**: Deploying workloads to AWS  
- **Wed**: Automating AWS deployments with CLI & SDKs  
- **Thu**: AWS IAM security best practices *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Deploy & secure an AWS app stack  

### Week 11 – Cloud Security
- **Mon**: Shared Responsibility Model  
- **Tue**: Identity & Access Management (IAM) in depth *(DevSecOps)*  
- **Wed**: Encryption in transit & at rest *(DevSecOps)*  
- **Thu**: Cloud security monitoring tools *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Harden AWS environment with security controls  

### Week 12 – Monitoring & Observability
- **Mon**: Introduction to logging & metrics  
- **Tue**: Prometheus & Grafana basics  
- **Wed**: Centralized logging with ELK/EFK stack  
- **Thu**: Security alerting with Falco *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Build a monitoring & alerting stack  

### Week 13 – CI/CD Advanced Workflows
- **Mon**: Multi-environment deployments  
- **Tue**: Blue/green & canary deployments  
- **Wed**: Rollback strategies  
- **Thu**: Pipeline compliance checks *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Deploy with a blue/green strategy & security gates  

### Week 14 – GitOps
- **Mon**: GitOps principles & workflow  
- **Tue**: ArgoCD basics  
- **Wed**: Flux basics  
- **Thu**: Adding policy checks to GitOps *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Secure GitOps deployment pipeline  

### Week 15 – Static & Dynamic Analysis
- **Mon**: SAST & DAST basics *(DevSecOps)*  
- **Tue**: Using Semgrep/SonarQube for SAST *(DevSecOps)*  
- **Wed**: DAST with OWASP ZAP *(DevSecOps)*  
- **Thu**: Automating scans in CI/CD *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Scan & secure a web app  

### Week 16 – Vulnerability Management
- **Mon**: CVEs, CVSS & severity scoring *(DevSecOps)*  
- **Tue**: Dependency scanning (Snyk, Dependabot) *(DevSecOps)*  
- **Wed**: SBOMs with Syft/Grype *(DevSecOps)*  
- **Thu**: Patch management automation *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Automated vulnerability scanning pipeline  

### Week 17 – Compliance & Governance
- **Mon**: Compliance in DevOps & DevSecOps *(DevSecOps)*  
- **Tue**: CIS Benchmarks & NIST frameworks *(DevSecOps)*  
- **Wed**: Compliance scanning with kube-bench/OpenSCAP *(DevSecOps)*  
- **Thu**: Automating compliance reports *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: CIS hardening for cloud & K8s  

### Week 18 – Incident Response
- **Mon**: Incident response lifecycle *(DevSecOps)*  
- **Tue**: Log collection & preservation *(DevSecOps)*  
- **Wed**: Root cause analysis *(DevSecOps)*  
- **Thu**: Writing incident playbooks *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Simulate & respond to a security incident  

### Week 19 – Threat Modeling & Attack Surface Reduction
- **Mon**: What is threat modeling? *(DevSecOps)*  
- **Tue**: STRIDE & DREAD frameworks *(DevSecOps)*  
- **Wed**: Reducing attack surface in apps & infra *(DevSecOps)*  
- **Thu**: Documenting threats & mitigations *(DevSecOps)*  
- **Fri**: 🚧 *Mini Project*: Threat model a cloud-native app  

### Week 20 – Supply Chain Security & Final Wrap-Up
- **Mon**: Supply chain security overview *(DevSecOps)*  
- **Tue**: Build provenance & SLSA framework *(DevSecOps)*  
- **Wed**: Signed artifacts & verification *(DevSecOps)*  
- **Thu**: Final knowledge review & portfolio building  
- **Fri**: 🎉 *Final Project*: Fully automated, secure CI/CD + GitOps pipeline  

---

## 📌 How to Follow Along
- 📅 New posts every **Monday–Friday**
- 📍 Daily updates on [LinkedIn](#) & [X (Twitter)](#)
- 🗂 Full write-ups and mini projects documented in this wiki
- 💬 Join the conversation using **#100DaysOfDevSecOps** & **#100DaysOfDevOps**
