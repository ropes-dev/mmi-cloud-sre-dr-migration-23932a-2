# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

I recommend Option B - Terraform managed golden image for provisioning the DHCP server VM.
--Configuration drift - OPtion B reduces drift by banking all the config into the image, ensuring consistency across deployments.
--Build and deploy time - Option B enables faster VM startup since the image is pre-configured, Option A required additional config steps post-deploy.
-- Reproducibility and auditability - Option Bs version - controlled image definition improves reproducibility and audit trails.
--Update propogation - Option A allows quicker config update without rebuilding images, but riks inconsistencies; Option b requires rebuilds, which can slow updates.
--Tooling complexity - Option B demands a more complex image build pipleine, while Option A is simpelr but less robust.

Overall, Option B aligns better with best pratices for immutable infrastructure and production reliability, despite the higher initial complexity.

---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

To prevent a backup job failureafrom silently going unnoticed until a DR test, I would implement automated alerting and monitoring on the the backup jobs status. 
Specifically,
--Configure the backup system or orchestration tool to send immediate failure alerts (email,SMS or incident management tool integration) whenever a backup job fails.
--Implement periodic backup verification or checksum validation to ensure backups are not only completed but also valid.
--Setup a daily or weekly health checks with dashboards and reports on backup success/failure trends.
--Optionally, I will add automated test restores ona schedule to verify backup integrity.

This single change by adding proactive alerting and monitoring ensures failure are detected and addressed promptly.

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

The first azure networking component I would check is the Network Security group (NSG) associated with restored VM's subnet or network interface. NSGs control inbound and outbound traffic riles, and during the DR failover, these rules might not be correctly configures or replicated, blocking database connectivity.

--I would firstly verify the NSG inbund rules allow traffic on the database port (ex: TCP 1433 for SQL Server)
from the VM's subnet or IP range.
-- Check the outbound rules on the VM's NSG to ensure it can reach the database subnet or IP.
-- Confrim that any VNet peering or VPN connections between the VM's virtual network and the database network are active and routing correctly.
-- Review if any Azure Firewall or Network Virtual Appliances are blockin traffic.
--Validate DNS resoltion on the VM to ensure it resolves the database hostname correctly.
-- Check the database endpoint IP or hostname changes during the failobver and update the connection strings or firewall rules.

This approach ensure that the network-level access is correytly configured and that the VM can communicate with the database after failover.