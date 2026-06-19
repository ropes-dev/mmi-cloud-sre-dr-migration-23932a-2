# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:** Option B
I would choose Option B because Terraform- Managed Golden Image it follow immutable infrastructure best practices, reduces confirguration drift, improve deployement speed, and ensure every DHCP server is deployed from same tested and versioned image. The tradeoff is additional image build and maintenance complexity but this can be controlled using packer, CI/CD pipelines, automated testing, vulenerability scanning and terraform based deployment.



---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**
Implement automated backup monitoring and alerting, perform regular backup validation and restore testing, and integarate backup job status into centralizes monitoring dashboards. Configure notifications for failed, missed, or incomplete backups and conduct periodic disaster recovery drills to verify recoverability.

<

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

I would first check the NSG(Azure Newtwork security Group) rules on the restored VM NIC/subnet and database subnet/private endpoint. Specifically, verify outbound access from the VM to the database on port 1433 and confirm inbound rules/firewall allow the restored VMs IP or subnet. Also check route tables, VNet peering, DNS/Private endpoint resolution, and Azure SQL firewall rules.
