# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

I will select option B, (golden image) becuase  in this case, deployment will be faster as compare to deployement from option a. 
And it will require less manual work which is also good. 

the only issue it can have is in this case, we need to maintain one more image. but it can be manageable, and faster deployemnt will matter more. 

---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

Yes, I have faced similar kind of issue, and we can fix this, by adding the monitoring and proper backup failure alerts system. 
so whenever there is anything failed, it should create a ticket.so team can take action on urgent basis. 
---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**
There can be multiple issues,but the first thing, I will check is firewall rules correct or not. 
Those rules shiuld be properly configured. I will check all allowed ports, and all source , all destinations allowed, all subnet rules also need to be checked.  this is important that VM can reach to DB. 
