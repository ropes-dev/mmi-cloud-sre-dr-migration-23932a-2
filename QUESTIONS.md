# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**
Option B 

Configuration drift - Option B  No drift
 Build Time vs Deploy Time - Faster Deployments  better for Scale & DR
 Reproducibility : Fully reproducible
 Auditability : Image versions + Terraaform = Full Traceability 
 Controlled, predicatble rollout - Update propagarion
 Tooling Complexity : Option A is simple and B is more moving parts

---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

Implement automatied monitoring with alerting on backup job failures and sucess validation 

- Configurable alerts 
Backup job failures, backup job not running on schedule
Add Post -back up validation checks verify backup integrity or test restore periodically 
ensure alerts are sent to on call - PagerDuty


The core issue  = silent failure
Fix = visibility +alerting 
Failure detection /Missed schedules/Early response

Create Action Group 

az monitor action-group create 
            --name
            --resource-group
            --short-name
            --action 

1. Recovery Services Vault 
2. Backup policy
3. Action Groups
4. Metric Alert





---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

I'd first check the network security group to ensure the required db port is allowed between the application and db subnets, and that no deny rules are blocking traffic after failover

In DR sceanrios , networking misconfigurations like NSGs or routing mismatches are the most common root cause when connectivity break. 


1. Check NSG rules
az network nsg rule list \
--resource-group 
--nsg-name
--output

2. Check effective NSG on VM
az network nic list-effective-nsg\
--name
--resource-group

3. Test Connectivity 
az network watcher test-connectivity  \
--source-resource
--dest-address
-dest-port 