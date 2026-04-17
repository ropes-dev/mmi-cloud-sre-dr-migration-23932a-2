# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**
Option B (Golden image) if consistency, auditability and minimizing configuration drift are top priorities, especially in production or regulated environments. Key trade-offs:
configuration drift: lower in golden image
build and deploy time: faster deploy in golden image, faster build in stock image.
Reproducibility and auditability: better in golden image.
updat propagation: simple in stock image, slower in golden image.
tooling complexity: higher in golden image.

---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

To prevent silent backup job failures, implement automated monitoring and alerting on backup job status. Automate failover backup jobs to avoid single point of failure. Enable backup job logging and verification to ensure backups complete successfully.

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**
The first Azure networking component to check is the NSG and specifically look for inbound and outbound securtiy rules that might blocking traffic on the required ports, VNet peering to cofirm network connectivity is intact, DNS resolution to ensure application can resolve the database hostname correctly.
