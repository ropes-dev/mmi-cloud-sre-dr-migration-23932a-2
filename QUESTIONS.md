# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

<!-- Add your answer here -->

---I would recommend Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

<!-- Add your answer here -->

---I suggest you for automated backups success or failure monitotoring and immediate alerting for failed backups and then will schedule recovery validation tests and after that i will add dashboard visibility for backup health so as per me these will prevent failures and improves overall recovery features.

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

<!-- Add your answer here -->Initially i will check for NSG configs and if the VM is online and the application is not connecting to DB it means that is blocked network communication.
So i will verify first inboud and outbound rules from NSG side then need to check the DB port is accessing or not and then will do dns resolution where it's causing issue exactly and also need to check vnet peering connectivity and then right ip assignment after failover.finally i would also verify the application VM is connecting to the DB or where it's causing issue.This is how I follow.
