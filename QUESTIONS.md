# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

In short, I would choose option B. Ensuring Terraform-managed golden image has multiple advantages over the Terraform-managed config only. 
1. Although we are source controlling both the config as well as the golden image, as an SRE (Site Reliability Engineer) my main reasoning comes down to ensuring the planning phase is well suitable and approved as part of code review. Also, once the planning phase is done in code review, I would save the plan and implement the exact plan in the production environment just like we deployed in Dev and Staging environment. This avoids any kind of drifting that happens in the Cloud environment between the period we approved a plan that is tested and/or validated. Thus avoiding any unexpected behaviors.
2. As prt of deploytime, since we will be using pre-baked image, I would also ensure all the VMs have this application installed. When a situation arise to increase the number of pods, we do not have to spend much time there to do a fresh install that is both time consuming as well as have multiple possibilities of failures. I would want to avoid such situation.  This approach helps me to ensure every step is well documented and accounted for since I will have this golden image is version controlled and every change is supposed to be approved by at least 2 approvers. In addition, I would also ensure the VMs are in different zones/data centers to make sure even if one data center goes down, we have other data centers/zones that will help with business continuity.

---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

First of, I would start with adding a monitor to get a page to the On-Call team so that this is not something we have to discover during some test that we might do once a week or month. I would want to know if something fails immediately. 
In addition, I want to ensure we have the right documentation from SME(Subject Matter Expert) for the On-Call team to follow and resolve the issue.
If business impact is noticed because of the database backup job failures - like database calls are taking longer to process as the data in the database is growing to an extent it is slowing the entire environment, I would create a problem ticket and ensure we setup a team to get this sorted based on the criticality of the situation. This helps establish a process. At the end, we want to conduct a PIR(Post Incident Review) or AAR(After Action Review) to take the learnings and ensure every individual component in the environment is audited and implement this solution accross the databases. I would not want to be in this situation again for any other database issues caused by a backup job failing silently.

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

Since the VM comes online but the application fails to connect to its database, there are two scenarios I would check.
1. Most of our applications have no credentials stored in configs. This pattern is what we used mainly in our apps in the past. However, there are instances where the tokens are not generated due to the network glitches. I would check the state of the VM and ensure the VM came online with the right network subnet as Azure pre-allocates the IP addreses based on the max pod count per container. If the max pod count times number of containers exceed the available slots in the subnet, that is a big issue. We have to check that first.
2. If the DB secrets are managed through Secrets manager, I would check the logs if the credentials are the issue. If the logs suggest "Invalid credentials", I will have to check with the DB owner and see if they accidently changed the DB/Schema password and forgot to change it in the secrets manager. Or if they tried to change secrets in the secret manager but somehow fat-fingured and botched the format of JSON/YAML. 

These are the two things I will check first. 
