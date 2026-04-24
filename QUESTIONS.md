# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

<!-- Add your answer here -->
I recommend Option B: Terraform managed golden image. While Option A offers lower initial tooling complexity, option B is superior for production grade SRE environments. By pre baking the DHCP configuration into a versioned image(using a tool like Packer), we eliminate deployment time failures caused by unreachable package repositories or broken configuration scripts. This approach significantly reduces Configuration Drift, as the state of the VM is defined at the image level rather than relying on the success of post deployment manual or scripted steps. Although it involves a slighlty longer build pipeline, the resulting deployment time is much faster and highly reproducible which is a critcal requirement for rapid recovery during an infrastructure failure. This strategy treats infrastructure as truly immutable, simplifying auditablilty and ensuring consistency across the hybrid environment.

---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

<!-- Add your answer here -->

To prevent silent backup failures the single most effective change would be the implementation of  Negative Mapping or Missing signal ALerting. Currently the system likely alerts only when a failure is detected, however if the backup process fails to start entirely no failure is logged,leading to silent gaps. I would configure a monitoring threshold that expects a Backup Complete metric within a specific time window. if that signal is not received, an automated high priority alert is triggered to the on call enginieer via an incident managemnet platform. To further harden this, I would integrate an Automated Restoration test into the monthly workflow, where a script attempts to mount the backup and verify the data integrity, ensuring the team is not just backing up the data but is actually guaranteed a recovery.
---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

<!-- Add your answer here -->

The first component I would investigate is Network Security Group(NSG) associated with either the database subnet or the application VMs netwrok interface. Specifically, I would look for a msimatch in Inbound Security Rules. During a failover, the restored VM might be assigned a new IP address or reside in a different subnet that is not yet whitelisted in the databse NSG. I would verify the private DNS Zone links, if the application uses a FQDN to connect to the database(mydb.priavtelink.database.windows.net), the restored VMs Virtual Network must have a valid link to that private DNS Zone to resolve the IP correctly. Finally I would check for any Rouet tables (UDRs) tahtr might be forcing traffic through a firewall or appliance that has not been configured to allow the new failover traffic flow.
