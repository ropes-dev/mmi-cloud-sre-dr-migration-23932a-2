# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**


Option B - Terraform-managed golden image, as it is fully configured and version-controlled we can just change the image version  and deploy it on the VM. This way you can reduce the build time as we don't need to update configuration details through version-controlled terraform code.It will also reduce the complexity.
---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

In this scenario, 
1) I will immediately reach out to the Database team and explain them the issue. If they are not able to resolve it then i will point it to backup database.
2) Will check why the job is failing and compare it with last successful job , fix the issue and move forward.

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

If a application failed to connect to db , i will follow below steps
1) Will check whether database is up and running and working as expected.
2) If database connection is working fine then will check whether the  credentials defined in the application for database are correct
3) I will check for the secrets in Azure Service Principal.
