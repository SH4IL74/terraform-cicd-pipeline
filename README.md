# Infrastructure CI/CD Pipeline with Terraform & LocalStack

![Terraform](https://img.shields.io/badge/Terraform-1.5+-7B42BC?style=flat&logo=terraform&logoColor=white)
![LocalStack](https://img.shields.io/badge/LocalStack-Local_Cloud-0052CC?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=flat&logo=github-actions&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue.svg)

An Infrastructure as Code (IaC) example that validates Terraform, provisions an S3 bucket and
SQS queue in **LocalStack**, and checks those resources in GitHub Actions.

---

## 📐 Architecture & Pipeline Workflow

This repository demonstrates validating and applying a small Terraform configuration against a
LocalStack container. Pull requests run validation and planning; pushes to `main` apply only to
LocalStack. The AWS provider endpoint is explicitly configured to keep these operations local.

This is a learning example, not a production AWS deployment. Do not remove the LocalStack endpoint
configuration or reuse the workflow against a real AWS account without a separate security review.

```text
[ Developer Push / Pull Request ]
              │
              ▼
┌──────────────────────────────────────────┐
│        GitHub Actions CI Workflow        │
│  1. Start pinned LocalStack container    │
│  2. `terraform fmt -check`               │
│  3. `terraform validate` and `plan`      │
└────────────────────┬─────────────────────┘
                     │
             (Merge to main)
                     │
                     ▼
┌──────────────────────────────────────────┐
│        GitHub Actions CD Workflow        │
│  • Apply only to the LocalStack endpoint │
│  • Verify the S3 bucket and SQS queue    │
└──────────────────────────────────────────┘