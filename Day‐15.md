
# Day 15: 🚧 Mini Project – Deploy Secure Cloud Infrastructure with Terraform

We’ve spent the past few days learning about:
- Risks in Infrastructure-as-Code (Day 11)
- Scanning IaC templates (Day 12)
- Security baselines in Terraform (Day 13)
- Integrating IaC scanning into pipelines (Day 14)

Now it’s time to **put it all together** with a mini project!  
Today, we’ll **deploy secure cloud infrastructure** on AWS using Terraform while enforcing **security best practices**.

---

## 🎯 Project Goal

Provision a **secure AWS VPC setup** with:
- Private & Public Subnets
- Security Groups with least privilege
- An EC2 instance with restricted SSH access
- S3 bucket with encryption enabled
- All IaC scanned using **Checkov** before deployment

---

## 🛠️ Steps

### 1. Initialize Terraform Project
```bash
mkdir day15-secure-terraform
cd day15-secure-terraform
terraform init
````

### 2. Define Secure Infrastructure (example: `main.tf`)

```hcl
provider "aws" {
  region = "us-east-1"
}

# Create a secure S3 bucket
resource "aws_s3_bucket" "secure_bucket" {
  bucket = "devsecops-secure-bucket"
}

# Enable encryption
resource "aws_s3_bucket_server_side_encryption_configuration" "secure_bucket_encryption" {
  bucket = aws_s3_bucket.secure_bucket.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

# Create a Security Group allowing only SSH from your IP
resource "aws_security_group" "ssh_access" {
  name        = "allow_ssh"
  description = "Allow SSH inbound traffic"

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["YOUR_IP/32"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### 3. Run IaC Scanning

Before deploying, run **Checkov**:

```bash
checkov -d .
```

This ensures:

* S3 bucket has encryption ✅
* Security Groups aren’t wide open ✅
* No hardcoded secrets ✅

### 4. Deploy Secure Infra

If scanning passes:

```bash
terraform apply
```

---

## 📊 Secure Workflow Diagram

```mermaid
flowchart TD
    A[Write Terraform Templates] --> B[Run IaC Scanner - Checkov/tfsec]
    B -->|Issues Found| C[Fix Misconfigurations 🚨]
    B -->|No Issues| D[terraform apply]
    D --> E[Deploy Secure AWS Infrastructure ✅]
```

---

## 📚 Resources

* [Terraform AWS Provider Docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
* [Checkov Quickstart](https://www.checkov.io/1.Welcome/Quick%20Start.html)
* [tfsec Documentation](https://aquasecurity.github.io/tfsec/latest/)

---

✅ **Key Takeaway:**
IaC is powerful, but *secure IaC is critical*.
Always scan templates → enforce baselines → deploy only if checks pass.
