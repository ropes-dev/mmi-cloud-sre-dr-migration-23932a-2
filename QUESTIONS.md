# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

<!-- Add your answer here -->

In this case, I would go with option A where we would be using a stock image and managing the setup through terraform or by using any automation scripts. In this approach, all the configuration stays in the code so it would be easier to track the changes, to mainatin consistency. It also makes audits eay because of version control system. 

The downsides in this approach is the deployment can take more time since the setup happens during the provisioning process.

In the Option B approach, the golden images, it gives faster deployment because everything is already  configured before. But the downside here is mainitaining images. Extra work needs to be done since every change needs a new image build and testing. Hence I ould prefer Option A over B.

---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

<!-- Add your answer here -->
Here, we can add automatic alerting part whenever a backup job fails. The single change i would make here is to implement monitoring part. For whatever backup job, if it fails, we can trigger an alert for that.

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

<!-- Add your answer here -->
In this scenario, first I would check the NSGs. I would verify whether the restored VM and database path allows the required port and source traffic. The issue can occure due to mismatch of network rules also. I would also look if there are any inbound rule on the database side allowing traffic  from the application VM's IP or subnet. Mostly it would be due to misconfiguration in the NSG rules.
