# Questions

**Question 1 — Terraform (State Management)**

Review the following Terraform remote state backend configuration used by a shared infrastructure team:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "tfstateaccount"
    container_name       = "tfstate"
    key                  = "dr-infra.tfstate"
  }
}
```

What operational risk does this configuration introduce for a team where multiple engineers are applying changes, and what is the simplest mitigation?

**Answer:**

The primary risk is state file corruption from concurrent `terraform apply` runs. Without state locking, two engineers applying changes simultaneously can both read the same state, produce conflicting writes, and leave the state file in an inconsistent or corrupted state that no longer reflects real infrastructure. The simplest mitigation is to enable state locking by adding a `use_azuread_auth = true` or, more directly, ensuring the Azure Storage backend's native lease-based locking is active — which it is by default when using the `azurerm` backend — and confirming no one has disabled it via `lock = false`. If the team has accidentally set `lock = false`, removing that line restores locking at zero additional cost. For teams that want an explicit, auditable lock, pairing the backend with an Azure Storage account that has soft-delete and versioning enabled adds a recovery path if the state is ever corrupted.

---

**Question 2 — Disaster Recovery**

A Rubrik backup job for a critical financial database has been failing silently for three days and is only discovered during a DR test. What process or tooling change would you recommend to catch this class of failure before it impacts a real recovery?

**Answer:**

The root cause is the absence of proactive alerting on backup job outcomes. The immediate fix is to configure Rubrik's built-in event notifications (or its REST API / syslog integration) to push failure and missed-SLA events to a ticketing or on-call system (e.g., PagerDuty, ServiceNow) so any failed job pages the on-call engineer within minutes rather than days. Beyond alerting, a complementary control is a scheduled "backup health" report — either a Rubrik report emailed daily or a monitoring query (Prometheus, Datadog, or a simple cron script hitting the Rubrik API) that asserts every protected object had a successful snapshot within its RPO window; if it did not, the check fails and raises an alert. Together these two changes — event-driven alerting for immediate failures and a periodic compliance check for missed jobs — close the gap between a silent failure and its discovery.

---

**Question 3 — Azure**

During a DR failover test for an Azure-hosted application, the restored VM comes online but the application fails to connect to its database. What Azure networking component would you check first, and what specifically would you look for?

**Answer:**

The first component to check is the Network Security Group (NSG) attached to either the database subnet or the restored VM's NIC. In a DR failover, the restored VM often lands in a different subnet, virtual network, or resource group than the original, meaning the NSG rules that permitted traffic in production (e.g., allow TCP 1433 from the app subnet) may not exist or may reference the wrong source IP range in the DR environment. Specifically, look for an inbound rule on the database NSG that allows the application VM's private IP or subnet CIDR on the database port, and verify there is no higher-priority deny rule blocking it. If the NSGs look correct, the secondary check is the route table (UDR) on the subnet to confirm traffic is not being sent through a firewall or NVA that has no rule permitting the database connection in the DR context.
