Perfect — this will flow nicely from Day 12 (IaC scanning).
For Day 13, we’ll cover Security Baselines in Terraform — how to define, enforce, and reuse them.


---

📄 day-13.md

# Day 13: Security Baselines in Terraform

Yesterday we explored scanning IaC templates with tools like Checkov and tfsec.  
Today, we take it further: **enforcing security baselines in Terraform**.

---

## 🛡️ What Are Security Baselines?

A **security baseline** is a set of minimum configurations that every infrastructure resource must comply with.  
Think of it as **security guardrails** built into your Terraform modules.

Examples:
- All S3 buckets must have encryption enabled.  
- Security groups must not allow `0.0.0.0/0` for SSH.  
- All databases must have backups enabled.  
- IAM roles must follow least privilege.  

By **baking these into Terraform modules**, you enforce consistency across environments.

---

## 🛠️ Implementing Security Baselines in Terraform

### 1. Secure Defaults in Modules
When writing Terraform modules, set **secure defaults** so developers don’t have to remember.

```hcl
# Example: S3 bucket module with secure defaults
resource "aws_s3_bucket" "secure_bucket" {
  bucket = var.bucket_name

  # Enforce encryption
  server_side_encryption_configuration {
    rule {
      apply_server_side_encryption_by_default {
        sse_algorithm = "AES256"
      }
    }
  }
  # Block public access
  acl    = "private"
}

```

✅ Now every bucket created via this module is encrypted and private by default.


---

2. Enforce Tagging Policies

Tagging is part of governance. Require tags in your modules:

variable "tags" {
  type        = map(string)
  description = "Tags for resources"
}

resource "aws_instance" "secure_instance" {
  ami           = "ami-123456"
  instance_type = "t3.micro"
  tags          = merge(var.tags, { "SecurityBaseline" = "true" })
}


---

3. Policy-as-Code (Sentinel / OPA)

Use policy engines to validate Terraform plans against baselines:

Terraform Sentinel (HashiCorp Cloud)

OPA (Open Policy Agent)


Example: Deny unencrypted S3 buckets

package terraform.security

deny[msg] {
  resource := input.resource_changes[_]
  resource.type == "aws_s3_bucket"
  not resource.change.after.server_side_encryption_configuration
  msg = sprintf("S3 bucket %s must have encryption enabled", [resource.address])
}


---

📊 Why Security Baselines Matter

Reduce human error (developers don’t need to remember every security rule).

Ensure compliance across teams and environments.

Act as a “secure foundation” for IaC.

Easier audits and reporting.



---

📚 References

[Terraform Module Design Patterns](https://developer.hashicorp.com/terraform/language/modules/develop/design)

[AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

[Open Policy Agent](https://www.openpolicyagent.org/)



---

✅ Key Takeaway:
Security baselines in Terraform = security built into the foundation, not bolted on later.