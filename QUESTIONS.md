# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

I recommend Option B - Terraform-managed golden image for provisioning the DHCP server VM. This approach builds 
and maintains a fully configured image, ensuring consistency and reducing configuration drift. Key trade-offs include:
-- Configuration Drift: Option B minimizes drift since the image is pre-baked with all configurations, wheras Option A applies config at Deploy time, which can lead to drift if scripts fail or change.
-- Update Propogation: Option B requires rebuilding and redeploying the golden image for the updates, which adds overhead but ensures all Vms are identical. Option A applies changes dynamically, easier for quick updates but less consistent.
-- Tooling Complexity: Option B needs additonal image build pipelines and version control, increasing complexity. Option A is simpler but less robust for complex setups.


---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

To prevent a backup job for a critical daatabase from ffailing silently and only being discovered during a DR test, I would implement the following single change:
-- Implement automated monitoring and alerting on backup job status: Configure the backup system or orchestation tool to emit explicit success or failure signals for every backup job run.Integrate these signals with a monitoring platform (ex: splunk, Dynatrace) to generate immediate alerts on any failure or anomaly. This ensures that failures are detected in real-time rather than during infrequent DR tests.

Additonal pratices I include:
-- Regular scheduled automated restore verification tests to validate backup integrity.
-- Detailed logging and audit trails for backup jobs to facilitate root cause analysis.
-- Escalation policies for alerts to ensure timely response.


---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

The first Azure networking component I would check is the Network Security Group (NSG) associated with the restored VM and the database subnet or NC. Specifically, I would look fir:
-- Inbound and outbound security rukes that might be blocking traffic on the databases port (ex: TCP 1433 for SQL server).
-- Whether the NSG rules allow traffic from the VM's subnet or IP range to the database subnet or IP.
-- Any recent changes or misconfigurations in NSG rules after failover that prevent connectivity.

Additionally, I would verify:
-- Azure Virtual Network (VNet) peering or subnets configurations to ensure the VM and database are in the same VNet or properly peered VNets.
-- Azure Firewall or any Network Virtual Appliances (NVAs) that might be filtering traffic.
-- DNS resolution to confirm the VM resolves the databse hostname correctly post-failover.