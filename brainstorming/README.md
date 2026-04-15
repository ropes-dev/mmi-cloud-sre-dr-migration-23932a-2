# Infrastructure Triage: Backup Automation & DR Validation

## Overview

Apex Asset Management runs a hybrid environment across Azure and on-prem Nutanix infrastructure, with a team that currently handles backup triage and DR validation manually. You'll answer three targeted questions drawn from the real operational challenges this team faces: codifying infrastructure governance with Terraform, automating repetitive alert triage, and confirming DR recoverability.

## File Structure

```
./
├── README.md          (this file)
└── QUESTIONS.md       (edit — add your answers here)
```

## [REQUIRED] Your Tasks

Answer all questions in [QUESTIONS.md](QUESTIONS.md).

**Question 1 — Terraform (State Management)**

Review the following Terraform remote state backend configuration used by a shared infrastructure team:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "tfstateaccount"
    container_name       = "tfstate"
    key                  = "dr-infra.tfstate"
  }
}
```

What operational risk does this configuration introduce for a team where multiple engineers are applying changes, and what is the simplest mitigation?

---

**Question 2 — Disaster Recovery**

A Rubrik backup job for a critical financial database has been failing silently for three days and is only discovered during a DR test. What process or tooling change would you recommend to catch this class of failure before it impacts a real recovery?

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?
