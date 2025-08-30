# Day 9: Pipeline Access Control

As pipelines grow in complexity, more people and services interact with them. Without proper access control, your CI/CD pipeline can become a high-value target for attackers.
A compromised pipeline = a compromised production environment.

## Objectives of Pipeline Access Control

- Restrict who can trigger, modify, or approve pipelines
- Prevent unauthorized access to secrets, environments, or deployment stages
- Enforce least privilege: users and services only get the access they need
- Ensure accountability with audit trails


## Best Practices

1. Role-Based Access Control (RBAC):
Assign roles (e.g., developer, reviewer, security engineer) with scoped permissions.

2. Principle of Least Privilege (PoLP): Developers shouldn’t have production deployment rights. Service accounts should only access the stages they need

3. Multi-Factor Authentication (MFA):
Enforce MFA for pipeline admins and anyone approving sensitive steps.

4. Protected Branches & Environments: Require approvals before merging into main or release branches. Lock production environments so only specific roles can deploy

5. Audit & Monitoring: Enable pipeline audit logs. Review who accessed or modified pipelines regularly

## Tools & Examples

- GitHub Actions: Protected branches, required reviews, environment secrets

- GitLab CI: Protected variables, deploy tokens, role-based permissions

- Jenkins: Role-based strategy plugins, folder-level permissions


## Example: GitHub Actions Environment Protection

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://myapp.com
    steps:
      - name: Deploy App
        run: ./deploy.sh
```
Here, deployments to production require approvals, and only certain users have permission.

## Key Takeaway

Pipelines are the gatekeepers to production.
If access control is weak, attackers can walk straight in. Strong RBAC, environment protections, and monitoring are essential.