# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

Go with Option B , Here is golden image , maintained internal organization verified with version  of scan image vulunerabilites, it is used across orgaznization . it has used approch of template , to pass required parameter in your terraform code of distributed version control system.

it has to maintain organization standards to use image , make your application uses template version . we maintained DCE (it distriubted cloud enablement) team take care of base image maintained with standards

terraform code based in the gitlab reposity to follow ci/cd process to merge request for main branch , build  , validation , deployments , maintained terraform state file from remote backup, 

it has go through version control system of gitlab build ,validation , deploy

make sure of organization level of use of terraform like  structure to maintain modules, providers.tf , main.tf , varibles,output.tf . to understand of format terraform code and review from team members.


with option-a ,it has support to deployment , but maintain of stock os image critical if it encounterd of vulnerabilties.

Terraform has dirft configuration  defect has to maintain proper state files like lock and unlock , to use single team member

In terraform has stages of :
Terraform init, plan , apply , destory

in terraform plan to validate any error to check , what was resource going to change. before terraform apply!

makesure corrospoding account has updated with proper resource in the console. to run output varible to see the resource.






---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

Diaster Recovery has to be proper plan and startegy using of any outage of failure.

Here we need to take care of replication of database to point multi regions.

here we need to test lower environment , make sure roles and policy of access databases.

maintain route53 to point multi region access based on the primary and secondary regions.

Daily backup need to take , contact central backup team , make sure available on the specficed account backup

DR has based on RTO (Recovery Time object) and RPO (Recovery point object) means DownTime and Dataloss

DR startegies
Backup & Restore 
pilot
warm standy 
multi site access

Need to main automation scripts, I was written python scripts database backup

1 ) Backup and Copy   (one account to other account using valut)
2 ) Restore (copy from valut)
3 ) Replication enabled (enable multi region)


---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

Look for error log , to find  any issue with in the network commpoents access with in vnet of subnets (public and private).
database will be in the private subnet cidr . does it have proper inbound and outbound rule configured . does it have configured NAT gateway to access on the database.

Test dababase connection with in vm able to connect , does it have any url , username and password changes are proper.

verify does it miss any permission to access on database with dba team.

if it network  failure  to see vpc logs to follow of packets source and destionation

look into application log insights.


<!-- Add your answer here -->
