# Prerequisites

## Project: Azure SOC Threat Detection Lab

## 1. Overview

This document outlines the technical, infrastructure, networking, software, administrative and security requirements necessary to implement the Azure SOC Threat Detection Lab.

The project builds on a previous hands-on implementation involving network traffic mirroring, network intrusion detection, security log ingestion, threat detection and incident investigation using Microsoft Azure, OWASP Juice Shop, Suricata IDS and Microsoft Sentinel.

Microsoft Security Copilot is excluded from this implementation.

## 2. Azure Subscription Requirements

- Active Microsoft Azure subscription.
- Sufficient Azure credits or an active billing account.
- Access to the Microsoft Azure Portal.
- Appropriate Azure Role-Based Access Control (RBAC) permissions.
- Azure region supporting Virtual Network TAP (VTAP).
- Supported Azure virtual machine SKUs.
- Sufficient compute, storage and networking resource quotas.
- Outbound internet connectivity for software installation and security updates.

### Required Azure Resource Providers

| Resource Provider | Purpose |
|---|---|
| Microsoft.Compute | Virtual machines and managed disks |
| Microsoft.Network | Virtual networks, NSGs and VTAP |
| Microsoft.OperationalInsights | Log Analytics workspace |
| Microsoft.Insights | Azure Monitor and Data Collection Rules |
| Microsoft.SecurityInsights | Microsoft Sentinel |
| Microsoft.Logic | Azure Logic Apps |
| Microsoft.ManagedIdentity | User-assigned managed identities, where required |
| Microsoft.Web | API connections and applicable Logic Apps hosting |

## 3. Azure Infrastructure Requirements

| Resource | Quantity | Purpose |
|---|---:|---|
| Resource Group | 1 | Centralised resource management |
| Virtual Network | 1 | Network isolation and connectivity |
| Subnets | 2 | Application and monitoring workload separation |
| Network Security Groups | 2 | Network traffic filtering |
| Ubuntu Virtual Machines | 3 | Host Juice Shop, Suricata IDS and security testing tools |
| Network Interfaces | 3 | Virtual machine connectivity |
| Managed OS Disks | 3 | Operating system and application storage |
| Azure Virtual Network TAP | 1 | Network traffic mirroring |
| Log Analytics Workspace | 1 | Centralised security log storage |
| Microsoft Sentinel | 1 enabled workspace | SIEM and security operations |
| Azure Monitor Agent | 1 | Security telemetry collection |
| Data Collection Rule | 1 | Log collection and transformation |
| DCR Association | 1 | Associate the DCR with the Suricata VM |
| Custom Log Table | 1 | Suricata security event storage |
| Azure Logic Apps | As required | Planned automated incident response |
| Microsoft Sentinel Workbook | 1 | Planned security monitoring and visualisation |

## 4. Virtual Machine Requirements

The lab uses three Ubuntu virtual machines deployed within the same Azure virtual network. The Juice Shop application and monitoring workloads operate in separate subnets, while the security testing VM is deployed in the monitoring subnet.

### 4.1 OWASP Juice Shop Virtual Machine

The application virtual machine hosts the intentionally vulnerable OWASP Juice Shop application using Docker. It serves as the target workload for controlled cybersecurity attack simulations.

| Configuration | Specification |
|---|---|
| Virtual Machine Name | vm-juice-shop |
| Operating System | Ubuntu Server 22.04 |
| Private IP Address | 10.0.1.4 |
| VM Size | Standard_D2s_v3 |
| Application Port | TCP 3000 |
| Authentication | SSH Key |
| Software | Docker Engine and OWASP Juice Shop |
| Network Role | VTAP traffic source |

### 4.2 Suricata IDS Virtual Machine

The monitoring virtual machine hosts Suricata IDS and receives mirrored network traffic from the Juice Shop virtual machine for packet inspection, intrusion detection and security telemetry generation.

| Configuration | Specification |
|---|---|
| Virtual Machine Name | vm-suricata-ids |
| Operating System | Ubuntu Server 22.04 |
| Private IP Address | 10.0.2.4 |
| VM Size | Standard_D2s_v3 |
| VXLAN Port | UDP 4789 |
| Authentication | SSH Key |
| Software | Suricata IDS and Azure Monitor Agent |
| Network Role | VTAP traffic destination |

### 4.3 Security Testing Virtual Machine

The security testing virtual machine provides an isolated environment for conducting authorised network reconnaissance, web application testing and controlled security simulations against the Juice Shop application.

| Configuration | Specification |
|---|---|
| Virtual Machine Name | vm-soc-scanner |
| Operating System | Ubuntu Server 22.04 |
| Private IP Address | 10.0.2.5 |
| VM Size | Standard_D2s_v3 |
| Authentication | SSH Key |
| Software | Nmap, OWASP ZAP and cURL |
| Network Role | Authorised security testing workstation |

The virtual machines use the actual configurations established during implementation. Resource sizes and operating system details should be treated as implementation-specific rather than universal deployment requirements.

## 5. Network Requirements

The three virtual machines are deployed within the same virtual network using separate application and monitoring subnets. The Juice Shop application operates in the application subnet, while the Suricata monitoring server and security testing workstation operate in the monitoring subnet.

### Network Configuration

| Component | Configuration |
|---|---|
| Virtual Network | vnet-soc-lab |
| Address Space | 10.0.0.0/16 |
| Application Subnet | snet-application |
| Application Subnet Range | 10.0.1.0/24 |
| Monitoring Subnet | snet-monitoring |
| Monitoring Subnet Range | 10.0.2.0/24 |
| Juice Shop Private IP | 10.0.1.4 |
| Suricata Private IP | 10.0.2.4 |
| Scanner Private IP | 10.0.2.5 |
| Application Port | TCP 3000 |
| VXLAN Port | UDP 4789 |
| Physical Network Interface | Source VM network interface (verify during deployment) |
| VXLAN Interface | vxlan0 |
| VXLAN Network Identifier | 27 |

### Required Network Ports

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | Secure SSH administration |
| 3000 | TCP | OWASP Juice Shop application access |
| 4789 | UDP | VXLAN traffic delivery |
| 443 | TCP | Azure Monitor communication and software downloads |
| 80 | TCP | Software repositories where required |
| 53 | TCP/UDP | DNS resolution |

Network Security Groups and host firewalls must be configured to allow required communication while preventing unauthorised access.

OWASP Juice Shop must only be accessible from authorised testing sources.

## 6. Azure Virtual Network TAP Requirements

Azure Virtual Network TAP is required to mirror network traffic from the Juice Shop virtual machine to the Suricata monitoring virtual machine.

The following requirements must be satisfied:

- Azure subscription with access to Virtual Network TAP.
- Supported Azure region.
- Supported source virtual machine SKU.
- Source and destination network interfaces.
- Source and destination resources within the same Azure region.
- Linux operating system supporting VXLAN.
- Sufficient network bandwidth and processing capacity.
- Support for the required VXLAN traffic delivery path.

### VTAP and VXLAN Configuration

| Configuration | Value |
|---|---|
| Traffic Source | Juice Shop VM NIC |
| Traffic Destination | Suricata VM NIC |
| Encapsulation Protocol | VXLAN |
| Destination Port | UDP 4789 |
| VXLAN Network Identifier | 27 |
| Physical Network Interface | Source VM network interface (verify during deployment) |
| VXLAN Interface | vxlan0 |
| Persistence Method | systemd service |
| Service File | /etc/systemd/system/vxlan0.service |
| Suricata Monitoring Interface | vxlan0 |

The VXLAN interface must remain persistent after a virtual machine restart to ensure continuous network traffic monitoring.

The actual physical interface name and VXLAN Network Identifier must be verified using packet capture before applying the configuration.

Azure Virtual Network TAP availability and compatibility must also be confirmed before deployment.

## 7. Software and Tools Requirements

### Juice Shop Virtual Machine

| Software | Purpose |
|---|---|
| Ubuntu Server | Linux operating system |
| Docker Engine | Container management |
| OWASP Juice Shop | Vulnerable web application |

### Suricata Virtual Machine

| Software | Purpose |
|---|---|
| Ubuntu Server | Linux operating system |
| Suricata IDS | Network intrusion detection |
| Suricata-update | Detection rule management |
| Emerging Threats Open Rules | Threat detection signatures |
| tcpdump | Network traffic capture and validation |
| jq | JSON log parsing and filtering |
| iproute2 | Network interface and VXLAN configuration |
| systemd | Service management and interface persistence |
| Azure Monitor Agent | Security log collection |

### Security Testing Workstation

| Tool | Purpose |
|---|---|
| Nmap | Network reconnaissance and port scanning |
| OWASP ZAP | Web application testing and crawling |
| cURL | HTTP requests and application testing |
| Web Browser | Application access and testing |
| SSH Client | Remote virtual machine administration |

### Documentation and Version Control

| Tool | Purpose |
|---|---|
| Visual Studio Code | Technical documentation and configuration editing |
| Git | Version control |
| GitHub | Project hosting and portfolio documentation |
| Markdown | Technical documentation formatting |
| Azure CLI | Optional Azure resource management |

Software versions should be documented during implementation to ensure reproducibility.

## 8. Microsoft Sentinel Requirements

Microsoft Sentinel provides centralised security monitoring, threat detection, incident investigation, threat hunting and security analytics. Security automation and response workflows are planned extensions and are not part of the implemented lab configuration.

The following components are required for the implemented security monitoring and log ingestion pipeline:

- Log Analytics Workspace.
- Microsoft Sentinel enabled on the workspace.
- Healthy Azure Linux Virtual Machine Agent.
- Azure Monitor Agent installed on the Suricata VM.
- Managed identity for agent authentication.
- Data Collection Rule.
- Data Collection Rule association.
- Custom Log Analytics table.
- Suricata EVE JSON logging.
- Outbound connectivity to Azure Monitor endpoints.
- Kusto Query Language (KQL).

### Log Ingestion Configuration

| Configuration | Value |
|---|---|
| Log Source | Suricata IDS |
| Primary Log File | /var/log/suricata/eve.json |
| Log Format | Newline-delimited JSON |
| Collection Agent | Azure Monitor Agent |
| Collection Method | Data Collection Rule |
| Custom Table | suricata_CL |
| Table Plan | Analytics |
| Destination | Log Analytics Workspace |
| SIEM Platform | Microsoft Sentinel |
| Query Language | KQL |

The Data Collection Rule collects Suricata EVE JSON records and routes the telemetry to the custom Log Analytics table.

The custom table uses the following schema:

| Column | Data Type |
|---|---|
| TimeGenerated | datetime |
| RawData | string |

The RawData column stores the original JSON event content, which can be parsed and analysed using Kusto Query Language (KQL).

Flow and HTTP telemetry are collected alongside detection alerts to support detection engineering, network activity analysis and threat hunting.

Alert-only telemetry may not provide sufficient visibility into all network connections, HTTP requests or authentication outcomes.

## 9. Administrative Roles and Permissions

The following Azure RBAC roles may be required to implement and manage the project.

| Azure RBAC Role | Purpose |
|---|---|
| Contributor | Deploy and manage Azure resources |
| Network Contributor | Manage virtual networks, NSGs and VTAP |
| Virtual Machine Contributor | Manage virtual machines |
| Monitoring Contributor | Configure Azure monitoring resources and DCRs |
| Log Analytics Contributor | Manage workspaces and custom tables |
| Microsoft Sentinel Contributor | Configure analytics and automation rules |
| Microsoft Sentinel Responder | Investigate and manage security incidents |
| Logic App Contributor | Create and manage security playbooks |
| Microsoft Sentinel Automation Contributor | Allow Sentinel to execute playbooks |
| Workbook Contributor | Create and manage monitoring workbooks |
| Role Based Access Control Administrator | Assign Azure RBAC permissions |

Permissions must be assigned according to the principle of least privilege.

Several of these roles have overlapping permissions. Only the roles necessary for each implementation activity should be assigned.

Separate managed identities should be used for automated security response workflows.

## 10. Security Automation Requirements

Azure Logic Apps and Microsoft Sentinel automation rules will be used to implement Security Orchestration, Automation and Response (SOAR).

The following requirements must be satisfied:

- Microsoft Sentinel automation rules.
- Azure Logic Apps.
- Microsoft Sentinel connector.
- Managed identity.
- Appropriate Azure RBAC permissions.
- Authorised email connector.
- Incident enrichment capabilities.
- Approval-based containment workflow.
- Restricted Network Security Group management permissions.
- Response validation and rollback procedures.

### Planned Automation Use Cases

- Automated security incident notification.
- Automated incident enrichment.
- Automated incident tagging.
- SOC email notification.
- Approval-based suspicious IP address blocking.
- Automated response validation.
- Containment rollback.

Automated containment must only be implemented after detection accuracy and response workflows have been validated.

## 11. Technical Knowledge Requirements

A fundamental understanding of the following concepts is recommended:

- Microsoft Azure administration.
- Linux system administration.
- TCP/IP networking.
- Virtual networks and subnetting.
- Network Security Groups.
- Network traffic mirroring.
- VXLAN encapsulation and decapsulation.
- Docker and containerisation.
- Network Intrusion Detection Systems.
- Security Information and Event Management.
- Kusto Query Language.
- Detection engineering.
- Security incident investigation.
- Threat hunting.
- Security Orchestration, Automation and Response.
- Git and GitHub version control.

## 12. Licensing and Cost Requirements

An active Azure subscription is required to support the deployment and operation of the lab.

Potential Azure charges include:

- Virtual machine compute consumption.
- Managed disk storage.
- Network traffic and traffic mirroring.
- Log Analytics data ingestion.
- Microsoft Sentinel consumption.
- Security log retention.
- Azure Logic Apps execution.
- Additional network connectivity services.

A Microsoft 365 E5 licence is not required for this project.

### Cost Optimisation

- Configure Azure budgets and spending alerts.
- Enable automatic virtual machine shutdown where appropriate.
- Deallocate virtual machines when they are not required.
- Monitor Log Analytics ingestion volume.
- Avoid duplicate security log ingestion.
- Remove unused Azure resources.
- Review Azure consumption regularly.

Azure budgets provide spending notifications but do not automatically stop resource consumption.

Detailed cost information is documented in [Cost-Estimation.md](./Cost-Estimation.md).

## 13. Security Requirements

The following security measures must be implemented throughout the project:

- Deploy resources within a dedicated Azure resource group.
- Isolate application and monitoring workloads.
- Implement SSH key-based authentication.
- Restrict SSH access to authorised administrative sources.
- Restrict access to OWASP Juice Shop.
- Perform attack simulations only within the authorised lab environment.
- Implement least-privilege access control.
- Use managed identities where supported.
- Require approval before automated containment actions.
- Protect credentials, API keys and authentication tokens.
- Redact sensitive information from implementation screenshots.
- Prevent the publication of confidential infrastructure information on GitHub.

## 14. Prerequisite Validation Checklist

### Azure Environment

- [ ] Active Azure subscription confirmed.
- [ ] Required resource providers registered.
- [ ] Azure region availability confirmed.
- [ ] Virtual Network TAP eligibility confirmed.
- [ ] Supported virtual machine SKUs confirmed.
- [ ] Compute and networking quotas verified.
- [ ] Required Azure RBAC permissions assigned.
- [ ] Azure budget and spending alerts configured.

### Network Environment

- [ ] Virtual network address space defined.
- [ ] Application subnet requirements defined.
- [ ] Monitoring subnet requirements defined.
- [ ] Private IP addresses confirmed.
- [ ] Required network ports identified.
- [ ] Secure administrative access planned.
- [ ] Authorised testing scope defined.

### Implementation Readiness

- [ ] Ubuntu operating system selected for all three virtual machines.
- [ ] Required software identified for the application, monitoring and testing environments.
- [ ] Security testing workstation requirements defined.
- [ ] VXLAN configuration requirements confirmed.
- [ ] Microsoft Sentinel requirements confirmed.
- [ ] Azure Monitor Agent requirements confirmed.
- [ ] Custom log table schema planned.
- [ ] SOAR automation requirements defined.
- [ ] GitHub repository created.
- [ ] Visual Studio Code and Git installed.

## 15. Implementation Validation

The following checks form part of the project's implementation validation activities. Their actual results and supporting evidence are documented within the corresponding implementation folders.

- Verify OWASP Juice Shop accessibility on TCP port 3000.
- Verify VXLAN traffic delivery to the Suricata VM.
- Verify decapsulated network traffic on vxlan0.
- Confirm VXLAN interface persistence after reboot.
- Verify Suricata service operation.
- Confirm Suricata EVE JSON log generation.
- Verify Azure Monitor Agent health.
- Validate Data Collection Rule association.
- Confirm security log ingestion into Microsoft Sentinel.
- Validate security detections and incident generation.



[Return to Project Overview](../README.md)
