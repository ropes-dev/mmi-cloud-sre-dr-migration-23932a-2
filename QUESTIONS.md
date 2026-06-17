# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

I would basically go for option B here - to use Terraform built golden image that will be wrapped in Terraform for the DHCP server. The reason I chose this is DHCP servers need to come up fast and has to be reliable during a Disaster recovery scenario. Like if you are using a Stock Image and having Terrafom apply all the config at the boot time, then we are adding complexity and failure points that too at the worst possible moment. There are few other reasons I would chose this like it eliminates the configuration drift while providing consistent and reliable deployments. and you know it also speeds up the VM provisioning. When it comes to compliance and auditability through versioned images it gets improved. There are also some drwabakcks that I can think of like the need to rebuild and maintain images whenver configuration changes, but I think this is generally acceptable for a production infrastructure.

---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

When a backup job for a critical database is failing silently, I would think of implementing automated backup monitoring with also the alerting. So , instead of assuming backups are successfull, we check every backup job so that failures immediately generate alerts through Azure Monitor, Log Analytics or something like Splunk. So we can achieve it like this, first by implementing backup validation as a separate process from backup itself. Then we can monitor the backup artifacts themselves like file sizes, growth patterns and checksums. And finally we build validation into our DR test cycles. So what I would say is treating backup validation as its own SLO, not just an afterthought.

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

So if the VM comes online but the application fails to connect to its database. I would first check the Network Security Group the NSG. I will verify that the NSG rules allow the outbound traffic from the application VM and inbound traffic to the database on the required port. Then I would also confirm that the correct subnet and NIC are correctly associated with the NSG, and also the routing should be correct and there should be no deny rules or any firewall settings blocking the communication. And if the NSG configuration is correct, I would then verify the private DNS and VPN connectivity between the application and database network
