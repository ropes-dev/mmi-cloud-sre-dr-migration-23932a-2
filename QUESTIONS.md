# Questions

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

**Answer:**

<!-- Add your answer here -->

---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

<!-- Add your answer here -->

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

<!-- Add your answer here -->
