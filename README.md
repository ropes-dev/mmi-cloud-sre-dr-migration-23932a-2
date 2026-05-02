# Infrastructure Triage: Backup Automation & DR Validation

## Overview

Apex Asset Management runs a hybrid environment across Azure and on-prem Nutanix infrastructure, with a team that currently handles backup triage and DR validation manually. You'll answer three targeted questions drawn from the real operational challenges this team faces: codifying infrastructure governance with Terraform, automating repetitive alert triage, and confirming DR recoverability.

## File Structure

```
./
├── README.md          (PROVIDED)
└── QUESTIONS.md       (EDIT THIS)
```

## [REQUIRED] Your Tasks

Answer all three questions in [QUESTIONS.md](QUESTIONS.md).

### Question 1 — Terraform (Image Management)

Your team uses Terraform to provision a VM for a DHCP server, but all DHCP setup — package installation, configuration file changes, and service enablement — is done manually after the VM is deployed. The team wants to eliminate these manual steps and is weighing two approaches:

- **Option A — Stock image + Terraform-managed config:** Terraform deploys a stock OS image and applies all DHCP configuration (package installs, file modifications, service enablement) through version-controlled Terraform code at deploy time.
- **Option B — Terraform-managed golden image:** Terraform builds and maintains a fully-configured DHCP image. Changes are made to the image definition (also version-controlled), a new image is captured, and all deployments use this pre-baked image.

Which approach would you recommend, and what are the key trade-offs between them? Consider: configuration drift, build and deploy time, reproducibility, auditability, update propagation, and tooling complexity.

I would recomend to go with Option B Terraform managed Golden Image. The golden Image would become the artifact and readily avaialble to spinup or auto scaling and for DR aswell.
and when ever there is an Update or ugrade in configuration, We can rebuilt the Image and pushed to artifact and use it.

---

### Question 2 — Disaster Recovery

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?
Configure and enable/setup  backup monitors and alerts . 
As it is Discovered during DR test meaning, this was not captured upfront , the failure might happen for multiple reasons() and is not identified earlier which is a flaw. 
would setup alerts for the backup ploices () identify the backup failures or and mised scheduled backups and analayze the Backup for Restore )

---

### Question 3 — Azure

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?
I would check the networking rules in the Network security group attached to the subnet group  if the App Ip are allowed to access the DB.
will check the Ingress rule(if the APP ips are allowed to access the DB port) If they are configured, will do a trace from App server to the DB ipIP hostname) and analyze for the packet loss, and try to fix. if it is at the route table or internet gateway.
also run dig command to identify if the DB hostname is resolvable from the APp server.(private endpoint might have challenges in )
We can even look back for the cross region network rules .
