# Planning and prerequisites

## Required resources
Azure subscription, resource group, VNet, two Ubuntu VMs, NSGs, eligible VTAP configuration, Log Analytics workspace, Sentinel, AMA, DCR and Logic Apps. Install Git, SSH client, Docker, Suricata, jq, tcpdump, Nmap and ZAP where relevant.

## Deployment gates
- Confirm VTAP regional availability, subscription eligibility, source SKU support and destination requirements with Microsoft before creating VMs. Standalone Suricata collector compatibility must be tested.
- Confirm network access to Azure management and monitoring endpoints and outbound package repositories.
- Confirm adequate compute, disk capacity, budget and data retention.
- Use an isolated authorised test environment; keep the vulnerable app private.

## RBAC
Use Contributor for lab resource deployment if appropriate, Network Contributor for network changes, Monitoring Contributor for DCRs, Log Analytics Contributor for workspace configuration, Sentinel Contributor for rules, Sentinel Responder for incident handling, Logic App Contributor for playbooks, and Sentinel Automation Contributor at the playbook resource group for Sentinel execution. Assign roles only where required; role assignment itself needs authorised RBAC administration.

## Cost planning
Use the Azure pricing calculator for two VMs, disks, monitoring ingestion, retention, TAP/networking, access path and Logic Apps. Set budget alerts and auto-shutdown; check that stopped VMs are deallocated. Actual cost is unverified.

## Checklist
- [ ] Subscription and region approved
- [ ] VTAP eligibility confirmed
- [ ] RBAC and budget established
- [ ] Private test connectivity established
- [ ] Resource naming and evidence handling agreed

References: [Microsoft VTAP](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-tap-overview), [Pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/).
