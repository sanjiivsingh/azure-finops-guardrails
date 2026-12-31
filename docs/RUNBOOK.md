# Azure FinOps Guardrails — Operational Runbook

## 1. Overview
Subscription budgets, cost anomaly alerts, tagging policy guardrails, and Infracost CI (`main.tf`, `.github/workflows/infracost.yml`).

## 2. Pre-Flight Validation
```bash
terraform init -backend=false
terraform fmt -check -recursive
terraform validate
```

## 3. Deployment & Cost Review
1. Supply required budget thresholds and alert email/action group IDs in `terraform.tfvars`.
2. Run `terraform plan` (and Infracost CI on PRs) to verify cost impact before applying.

## 4. Alert Response
- **Budget threshold breached (80% / 100%):** Identify top cost-driving resource groups in Azure Cost Analysis, verify non-prod auto-shutdown/rightsizing, and review recent Terraform applies.
