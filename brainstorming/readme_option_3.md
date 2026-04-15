# SRE Automation & Recovery: Incremental Wins in a Hybrid Cloud Environment

## Overview

Veritas Investment Group is operationalizing its DR environment following a datacenter migration and needs an SRE who can both execute and mentor. You'll answer three targeted questions covering Terraform governance in Azure, DR recovery objectives, and practical automation opportunities for a team that currently handles toil manually.

## File Structure

```
./
├── README.md          (this file)
└── QUESTIONS.md       (edit — add your answers here)
```

## [REQUIRED] Your Tasks

Answer all questions in [QUESTIONS.md](QUESTIONS.md).

**Question 1 — Terraform / Azure (Policy as Code)**

Review the following Terraform resource block deploying an Azure storage account used to retain backup snapshots:

```hcl
resource "azurerm_storage_account" "backup_store" {
  name                     = "backupstore"
  resource_group_name      = "rg-backup"
  location                 = "eastus"
  account_tier             = "Standard"
  account_replication_type = "LRS"

  allow_nested_items_to_be_public = true
}
```

Identify the two most critical issues in this configuration for a financial services regulated environment, and state what you would change for each.

---

**Question 2 — Disaster Recovery**

When planning recovery sequencing for a multi-tier financial application during a DR failover, what single criterion most determines the order in which you bring services online?

---

**Question 3 — Azure / Automation**

A low-automation SRE team currently reviews XDR/security alerts manually each morning. What is one specific Azure-native capability you would use to reduce that daily manual triage burden, and what type of alert would you prioritize automating first?
