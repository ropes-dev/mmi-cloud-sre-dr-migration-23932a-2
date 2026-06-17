# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

<!-- Add your answer here --> So, while my approach is Option B: because Consistency and reproductability because evry deployement uses the exact same pre-configured image and also reducing configuration drift betwee environments and also fast provisioning
because sincepackages configuration files, and also services are already baked into the image, deployement is significantly faster.
and also auditability: image definitions and buld pipelines can be version controlled like providing a clear history of changes.
and atlast reliability , while it reduces the risk of deployement like failures which are xaused by the configuration scripts , package repository issues or missed manual steps, these option B approach i follow.
---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

<!-- Add your answer here  --> so as per my perspective i will do this one last single change to prvent this DR to happen again, if a DR failover test involves a business critical, i would verify the infrastructure health, like application services and also database connectivityand atlast data integrity as well first, then i would like to do the test critical business functionand integration mainly to insure whether the application is fully operational. in further to prevent the failovers , i would perform the root cause analysis(RCA), update the DR runbooks, automate validation checks. and also conduct regular dr testing to improve recover reliability and it will also reduce risks.

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

<!-- Add your answer here -->
So during the DR failover test for an azure -hosted application, i would firstly verify the network connectivity you know, by checking ip configuration, DNS resolution, like routing, firewall rules and also as load balancer settings too. than i would review the application as well and also system logs to identify any errors connection between the application and database.
 Finally to prevent the future issues, i would document the root cause, and also updating the dr procedures, like automate post-failover validation checks, and include network connectivity testings as part of every dr exercise, this i how would solve each and evry situation as per my experience and knowledge consideration, and also it hepls me to solve in quicker way i think so and i belive .