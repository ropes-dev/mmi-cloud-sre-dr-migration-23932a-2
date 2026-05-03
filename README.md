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

---I recommend option B as it is a fully configured DHCP image and version controlled and if any drift is detected we can rolback to the previous version through rollback and it eliminates the time to enter every configuration manually. It can also be used as a reusable module and stored in reositories.


### Question 2 — Disaster Recovery

A backup job for a critical database has been failing silently and is only discovered during a DR test. What single change would you make to prevent this from happening again?

---Take incremental backups instead of a full-backup.


### Question 3 — Azure

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?
I would check the Azure Vnets, security groups, and nework connectivity between dataabase and VM.

