# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

<!-- Add your answer here -->
Option-A, Reson being in this case the stock image cabe used in all the regions and environmnets. Which helps in testing in lower environments much easy and consistancy is maintained thorughout all the regions.

Why i think option b is not an ideal option is, every time there comes a change we would need to buit a new image, whihc implies even if there are changes atht needed with respect to lower env and prod env. In such case the consistancy will be missed, not to forgot each and everytime there ie change a new version of golden imga ewill be cretaed, which means all the practical working chanhges for each env will have a diferent images which implies in running the app as seperate one in each region. 

Waht weighs more in Opt-A, Once the image is being built the rest of tooling setup, deploy time, confit changes and auditability will be easy as there chnages between the environments is minimals and retracable with the recent updagrades and rollbakc process. Even if there comes an issue in future the individuality of the system config and co-existean only thorugh terrform will give more scope to find the issues during any Incident or in any unexpceted downtime of application. which i clearly not see in golden image. Golden image is an idela case only if all the environments  have same configuratuon irrrespect certs, security gates, networka nd traffic. 
Such reasons made me to lean with Optiosn-A.

---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

<!-- Add your answer here -->
Assumeing that the monitoring is not enabled for job failure  for this db. 

I would start with comparing both the DB if there is any issue with the replication an dany size differences between them. I will start with looking into the logs / events of this db and look thorugh the failing backup job. 

One change that i would do is to compare the configs for both and copy/update the replictaion process file with the original.
Once this done wil be creating alerts for any odd/ unusual behaviours of this db. 

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

<!-- Add your answer here -->

I will start with looking the number of VM's running currently and recent changes wto the. and the database. 

1) I would specifically look for the certs first in mind, as lack of cet update and expired certs will result in the process of failing the connecting between DB to VM.

2)There is special case where the replictaion/update of security policies on DR of applictaion will also result in the VM being up but the DB unable to reach to system.

3) If the VM after restart is using the primary application connections, configs ratahe rthan DR one. This will be ignored in most of the cases as in few organizations they use similar connection / cerst as this will used for immideate connection. However, this is not ideal case in this situatiion as we are doing a failover, in whihc the test is to check if the trafiic is moving to the DR instead of Primary. Ofent in such cases it is ignored that the system might take the primary configs and stil will not be upgraded. In such senarios the system will come with such issues.