# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

I would recommend Option B, the Terraform managed golfen image. The main reason is consistency. Every VM i screated from the same pre-configured image, so there is less chance of configuration drift between servers. It also reduces deployment time because the software and configuration are already baked into the image. The dowside is that any change requires creating and maintaining a new image, which adds some operational overhead.

Option A is easier to maintain because everything is done through Terraform code, but deployments take longer and there is more risk of something failing during provisioning.

For a DHCP server and especially for DR scenarios where fast recovery is important, I would prefer option B because it provides more predictable deployments.

---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

I would add monitoring and alerting for backup failures.The biggets issue here is not that the backup failed, but that nobody knew it failed until the DR test. 
If backup jobs are monitored and generate alerts when they fail, the team can address the issue immediately instead of discovering it during a recovery event. Backup success should be treated as a monitored service, just like application availability.

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

The first thing I would check is the Network Security Group (NSG) . Since the VM is running but cannot connect to the database ports are allowed between the application ports are allowed between the application server and the database. 

I would also check whether the correct NSG is attached to the subnet or network interface after the failover. Sometimes DR environments have slightly different network configuration than production. 

If the NSG looks correct, I would then verify routing and DNS resolution to make sure the application is trying to reach the correct database endpoint.
