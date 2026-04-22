# Questions

**Question 1 — Terraform (Image Management)**

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

**Answer:**

<!-- Add your answer here -->

I ended up leaning toward the golden image thing. mainly because of the drift problem. That's what kind of stuck with me. Like, if Terraform is doing everything after the VM is created, it should work, but i have seen cases where one step fails silebtly or someone logs in later and changes something. Then suddenly two VMs aren't really the same anymore.
With a golden image, I just felt more confident.Everything is already set before the VM even starts, so you are not depending on a bunch of steps running perfectly everytime. It is kind of like, you just spin it up and it is ready.
Reproducibility also felt easier that way. Same image, same result. And for audit, you can just check which image version was used instead of digging through what scripts ran.
But yes, there is a cost. Building and maintaining the images takes time and even a small change means rebuilding the whole thing. That part felt a bit heavy. Terraform  only is definitely quicker for small tweaks, I won't argie that. I just did not trust it as much once things grow.
---

**Question 2 — Disaster Recovery**

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

**Answer:**

<!-- Add your answer here -->
So what stood out to me was not really that the backup, but that it failed silently. Like, the system as just letting it fail and nobody knew until the DR rest, which is kind of worst time to find out. So the one change i would make is adding an alert on backup job failure, but specifically something that triggers if a backup doesn't succeed within the expected window. Not just error logs, an actual notification.
I would probably tie it to last successful run or job status. If it misses eben once, someone should know immediately.
---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

<!-- Add your answer here -->
So I first thought of NSG because that is usually the easiest place where things just get blocked without being obvious. The VM coming up fine but not reaching the Db kind of points to traffic being stopped somewhere.
I would check the NSG on the VM or subnet and look at outbound rules from the app and inbound on the DB side. mainly whether the Db port is allowed and if the source IP range changed after DR.
And also the rule prority, because I have seen allow rules sitting below a deny and never getting hit.
I would also quickly check if DB is being resolved correctly, like DNS or private endpoiny stuff, just in case the connection is not even reaching the right place.