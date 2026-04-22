# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

<!-- Add your answer here -->
So I would stick with Option B. The main thing I noticed is they are trying to remove manual steps, and golden image kind of kills that problem at the root. You  pre-baking everything, test it once, and then every VM comes out identical. So config drift is basically minimized, and reproducibility is much stronger. Audit wise also since image versions are fixed, it is easier to track what changed.
But, build time increases because now you need to create and maintain images. Deploy time is actually faster though, since VM bootswith everything ready. Updates are slower to propagate. You have to rebuild the image and redeploy instead of just changing Terraform code.
Option A fekt simpler tooling wise and quicker for small updates, but I did not like that it depends on runtime config, more chances for inconsistencies.

---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

<!-- Add your answer here -->
Here, I would add active monitoring with alerting on backup job failures. That the one change i would like to make.Because the real issue I noticed isn't backups failed, it is that they failed silently and nobody knew until DR testing.
And I would make it not just failure based but also time based, like if a backup hasn't suceeded in, say, the last 24 hours, it should alert. That way even missed runs get caught.
Honestly, logs alone aren't enough here. Someone has to be notified automatically. Once that's in place, failures become visible immediately instead of weeks later.



---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

<!-- Add your answer here -->
So I would start with the Network Security Group. That is the first thing i ould go to. Because the VM is up, so Iam assuming basuc connectivity is fine, but something is blocking app-to-database traffic.
What I would actually check is whether the DB port is allowed, like 1433 or whatever is being used, from the app VM subnet to the DB. And also the rule priority, because I have seen cases where an allow rule exists but a higher priority deny just overrides it.
And then I would check if the destination IP or private endpoint changes after failover, and whether NSG rules still match that, if not traffic just won't reach.