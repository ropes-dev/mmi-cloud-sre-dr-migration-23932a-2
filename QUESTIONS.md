# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

<!-- Add your answer here -->
I would go with option B, using terraform managed golden images. For something like DHCP server where the configuration doesn't change frequency and consistency is important. A pre-baked image gives faster deployments and reduces configuration drifts because every VM starts with same validated baseline.Option A is more flexible and easier for a frequent configuration updates, but deployemnt time is longer and there is a risk of differences between environments if something fails during provisions. in most production environments espiciall for critical services, I would prefer the golden image approach for better reproducibility and operation stability. 
---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

<!-- Add your answer here -->
The single most important change I would make is implementing proactive monitoring and alerting backup success and failure status. A backup is only useful if we know it completed successfully, so I would configure alerts to notify the support team immediately when the backup fails, si skipped, or does not complete within the expected window. That way the issue is identified and fixed in real time instead of being discovered months later during DR test.

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

<!-- Add your answer here -->
I would first check the newtwork security groups (NSG) associated with the application VM subnet and the database subnet. In a DR failover, the VM may come up successfully but required database ports or souce or destination rules might not have been replicated correctly in the recovery environment. I would verify Database endpoints are reachable, the required ports are allowed and the route tables and DNS resolutions are also pointing to correct DR resources.
