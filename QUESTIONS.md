# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

<!-- Add your answer here -->
recommendation would be 
where we  an create DHCP server image , install, configure and then we can do the infra changes by  VM creation , DNS recored or other security groups etc., 
so that it reduces manual post build configuration
also reduces any othe drift configuratins , can be easy for compliance auditing and its add more consistency to the deployments and futher cahnges 
---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

so in this case we cae create some automated  or pro active health monitoring we usually recoomend evere 45 ,mns monitoiring supppose if we have backup job whwere we cam check the status checks success vs faliure rates , if we have set up monitoring under few toosl like cloud watch alerting system or Azure monitor and then  we send the notifications using SNS service or alertmanager so that we can identify the issues faster and then prevents id there is backend failures and silent backup failures or like any unknown events or any recovery gaps, also we can check critical database that have susscessful backup and should be able to pass the restore capabilities .This wasy we can address the rootcause and be successfulll during the Drtest , by adding the backup failure silently and alterting can be integtrated vis ITSM tools
---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

I specifically look for subne/NIC 
what if the tarffic is allowed from the restored application VM subnet, I would verify the restored application weather the VM has the correct inbound/outbound connection that is accesible to the database tier
Also i would check NSG rule on the appalication VM and dataabse VN subnet/IP and then veriy thode ip range is allowed to communicate with the database on the required port. iF NSG rules were correct will validate teh VNet peering , private DNS resolution and the route tables,as they commonly failes due to network dependancies that are not being able to replicated.
