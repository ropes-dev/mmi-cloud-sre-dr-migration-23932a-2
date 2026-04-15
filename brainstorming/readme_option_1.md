# DR Readiness Assessment: Vault Configuration & Recovery Sequencing

## Overview

Meridian Capital is in the middle of a Dallas data center exit and needs to validate its disaster recovery posture before cutover. You'll answer three targeted questions covering Terraform-managed Azure infrastructure, DR validation, and hybrid environment recovery — the same challenges the team faces daily.

## File Structure

```
./
├── README.md          (this file)
└── QUESTIONS.md       (edit — add your answers here)
```

## [REQUIRED] Your Tasks

Answer all questions in [QUESTIONS.md](QUESTIONS.md).

**Question 1 — Terraform / Azure (IaC Review)**

Review the following Terraform snippet that provisions an Azure Recovery Services Vault for a regulated financial environment:

```hcl
resource "azurerm_recovery_services_vault" "dr_vault" {
  name                = "meridian-dr-vault"
  location            = "eastus"
  resource_group_name = "rg-dr"
  sku                 = "Standard"

  soft_delete_enabled = false
}
```

What single change to this configuration most directly reduces risk in a governance-heavy, regulated environment, and why?

---

**Question 2 — Disaster Recovery**

After migrating backup jobs to a new DR environment during a datacenter exit, what is the first validation step you would perform to confirm the environment is operationally ready before declaring the cutover complete?

---

**Question 3 — Azure / Hybrid DR**

In a hybrid environment with on-prem Nutanix VMs and Azure-hosted workloads, which Azure service would you use to centralize visibility into backup job health and alert on failures — and why is a centralized view important for a low-automation SRE team?
