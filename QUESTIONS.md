# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

<The team is trying to remove manual steps while also making sure that the solution is simple, auditable and easy to update. Terraform has the capability to deploy the VM, apply DHCP package install, config files and service enablement as code. Considering these capabilities I would recommend option A to use stock image with Terraform managed configuration for the DHCP VM.
Trade-offs:
Configuration- 
Both the methods reduce drift but the difference is about how the image is built. In case of option A, the desired configuration is stored in Terraform and can be reapplied during deployment. Whereas, Option B the image can become stale if not rebuilt often.
Build and Deploy time:
The build and deploy time for option B is faster beacuse the DHCP setup is already baked into the setup but in case of option A it is slower as the packages and configuration are applied at the time of deployment.
Auditability:
There isnt a significant tradeoff in terms of auditability as both of them provide audit capabilities if they are version controlled. Option A is slightly easier because changes are visible in the Terraform directly.
Reproduciblity: 
Option B has more reproducibility over A as every VM starts from the same pre-build image. Option A depends on the pacakge repositories and scripts to consider its reproducibility capabilities.
Update Propogation:
Option A propogates the changes on the next Terraform apply or redeploy while option B we need to rebuild and publish a new golden image before deployments receive the change.
Tooling Complexity:Option A is simpler option B requires image building , Image versioning
Conclusion: Use Option A unless DHCP server needs to be deployed more frequently and extremely quickly
Option A gives balance of automation, Simplicity and reduce operation risks.

---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

<yes Automated alertingon backup jobs failure(Miseed backup)
What this solves :
Eliminate silent failures
Real time Visisbilty of backup health
Removes dependency on periodic DR tests for detection
How to implement:
1)Enable montioring
2)Create alerts :
         Backup jobs Failure Events
         Backup job not running in expected window
3)Automated restore validation>

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

<In the above scenario i would start with NSG and check if the ports are allowed as needed and also check the nacl's are allowed for the DB to connect as needed and i would also check the apigateway level and load balancer level if something is blocked using traceroute and netcat commands and check if everything is going through as needed or any request is blocked>
