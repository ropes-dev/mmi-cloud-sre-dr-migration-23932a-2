# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

Option A
 Trade offs: 
 Configurations Drift - low if all configs is managed through terraform and applied consistently
 Build & deploy - Slower than a golden image because software installation and config occur during deployment 
 Reproducibility - high, since infrastructure and configuration are version controlled
 Auditability - excellent, as all changes are visible in Git history and Terraform plans
 Update Propagation - Simple, update the code and future deployments receive change
 Tooling Complexity - Lower because there is no need for image building pipelines or image lifecycle management.

 this offers the best balance of maintainability , auditability and operational simplicity.

---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

Implement automated monitoring and alerting for backup failures and stale backups. This ensures backup issues are detected immediately instead of being discovered during DR test.

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

I will first check the NSG( Network Securtiy Group) rules and ensure the restored VM can reach the database on the req port for example like 1433 for SQL server I would look for blocked inbound/outbound traffic, incorrect subnet associations or missing DR network rules 
