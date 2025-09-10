
# 📘 Day 17: Minimizing Container Attack Surface

Containers are powerful because they package everything needed to run an application — but this also makes them a target.
If your container image includes unnecessary tools, services, or privileges, it **expands the attack surface** an attacker could exploit.

## 🔑 Key Concepts

* **Attack Surface** → The sum of all possible entry points an attacker could exploit.
* **Principle of Least Privilege** → Containers (and their processes) should only run with the **minimum privileges and dependencies** required.
* **Smaller Surface = Better Security** → The fewer components inside an image, the fewer vulnerabilities exist.

## 🛠️ Practical Techniques to Minimize Attack Surface

1. **Use Minimal Base Images**

   * Prefer `alpine`, `distroless`, or other slim images over `ubuntu` or `debian`.
   * Example:

     ```dockerfile
     FROM node:18-alpine
     ```

2. **Multi-stage Builds**

   * Build dependencies in one stage, copy only the required binaries into the final image.
   * Example:

     ```dockerfile
     FROM golang:1.21 AS builder
     WORKDIR /app
     COPY . .
     RUN go build -o main .

     FROM gcr.io/distroless/base
     COPY --from=builder /app/main /
     CMD ["/main"]
     ```

3. **Remove Unnecessary Packages/Tools**

   * Avoid adding `curl`, `vim`, or build tools in the final image unless absolutely required.

4. **Run as Non-Root User**

   * Add a non-root user and run processes under that account.

     ```dockerfile
     RUN addgroup -S app && adduser -S app -G app
     USER app
     ```

5. **Disable Unused Ports & Services**

   * Expose only what the app really needs.

6. **Apply Read-Only File Systems**

   * Mount root file systems as read-only in Kubernetes or Docker runtime.

---

## 📊 Visual Workflow

```mermaid
flowchart TD
    A[Start with Secure Base Image] --> B[Remove Unnecessary Packages]
    B --> C[Use Multi-stage Builds]
    C --> D[Run as Non-root User]
    D --> E[Limit Exposed Ports/Services]
    E --> F[Enforce Read-only Filesystem]
    F --> G[Minimal, Hardened Container]
```

---

## 📌 Takeaway

Every extra package or privilege in a container = an extra opportunity for attackers.
By adopting minimal base images, least privilege, and multi-stage builds, you shrink the attack surface and reduce your container risk footprint.