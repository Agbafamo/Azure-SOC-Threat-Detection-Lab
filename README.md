# Azure SOC Threat Detection Lab

## Project Overview

This project focuses on the design and implementation of a cloud-based Security Operations Center (SOC) environment for monitoring, detecting, investigating and responding to cyber threats targeting a web application hosted in Microsoft Azure.

The motivation behind this project is to demonstrate how an organisation can gain visibility into network traffic, identify potentially malicious activities and transform network security telemetry into actionable security incidents through the integration of a Network Intrusion Detection System (NIDS) and a Security Information and Event Management (SIEM) platform.

OWASP Juice Shop, an intentionally vulnerable web application, serves as the monitored workload. The application is deployed using Docker on an Ubuntu virtual machine within Microsoft Azure.

Instead of deploying the intrusion detection system directly on the application server, a dedicated Suricata IDS virtual machine is used to inspect network traffic mirrored from the application server through Azure Virtual Network TAP (VTAP).

The mirrored traffic is delivered through VXLAN encapsulation and decapsulated on the monitoring server using a dedicated VXLAN interface (`vxlan0`). Suricata inspects the network packets and generates structured security telemetry based on configured detection signatures.

The generated security telemetry is collected using Azure Monitor Agent (AMA) and ingested into a custom Log Analytics table through a Data Collection Rule (DCR). Microsoft Sentinel serves as the central platform for security monitoring, detection engineering, incident investigation and threat hunting.

Controlled attack simulations against OWASP Juice Shop are used to evaluate the effectiveness of the security monitoring architecture. Custom Kusto Query Language (KQL) queries and Microsoft Sentinel analytics rules are developed and tuned to identify suspicious network activities and generate actionable security incidents.

The project also incorporates Security Orchestration, Automation and Response (SOAR) using Azure Logic Apps to support automated incident notification, enrichment and approval-based containment.

Microsoft Sentinel Workbooks provide centralised visibility into detected threats, attack trends, security incidents and network security activities.

The project demonstrates an end-to-end security operations lifecycle, from network traffic collection and intrusion detection to incident investigation, threat hunting and automated incident response.

## Problem Statement

Deploying applications within a cloud environment does not automatically provide sufficient visibility into the network activities targeting those applications.

Without a dedicated security monitoring solution, activities such as network reconnaissance, suspicious connection attempts, vulnerability scanning and web application exploitation attempts may remain unidentified or inadequately investigated.

Furthermore, collecting security events without effective detection engineering, correlation and incident management can result in excessive alerts, false positives and delayed incident response.

This project addresses these challenges by integrating network traffic mirroring, intrusion detection, centralised security telemetry collection, custom threat detection and automated incident response within a unified Azure-based security monitoring architecture.

## Project Objectives

- Design and deploy a cloud-based security monitoring infrastructure in Microsoft Azure.
- Deploy OWASP Juice Shop as an intentionally vulnerable monitored application.
- Implement network traffic mirroring using Azure Virtual Network TAP.
- Configure VXLAN decapsulation on a dedicated monitoring server.
- Deploy Suricata IDS for independent network traffic inspection.
- Integrate Suricata security telemetry with Microsoft Sentinel.
- Conduct controlled network and web application attack simulations.
- Develop custom threat detection queries using KQL.
- Implement and tune Microsoft Sentinel analytics rules.
- Reduce excessive incident generation and false positives.
- Perform security incident triage, investigation and classification.
- Conduct proactive threat hunting using collected network telemetry.
- Implement automated incident notification, enrichment and approval-based containment.
- Develop security monitoring dashboards using Microsoft Sentinel Workbooks.
- Document technical challenges, implementation evidence and lessons learned.

## Project Architecture

![Azure SOC Architecture](./01-Architecture/architecture.svg)

The architecture consists of two Ubuntu virtual machines deployed within the same Azure Virtual Network but located in separate subnets.

### Application Server — OWASP Juice Shop

The application server hosts OWASP Juice Shop using Docker and provides the monitored workload for controlled security testing.

The application operates on TCP port 3000.

### Network Monitoring Server — Suricata IDS

The monitoring server receives mirrored network traffic from the application server through Azure Virtual Network TAP.

The received VXLAN-encapsulated traffic is decapsulated through the `vxlan0` interface and inspected by Suricata.

Suricata generates structured network security telemetry in EVE JSON format, including alerts, network flows and application-layer events, depending on the configured logging options.

### Security Log Collection

Azure Monitor Agent collects Suricata security telemetry and forwards it to a Log Analytics Workspace through a configured Data Collection Rule.

The telemetry is stored in a dedicated custom table for security analysis.

### Microsoft Sentinel

Microsoft Sentinel provides centralised security monitoring, custom threat detection, incident management and proactive threat hunting.

Custom KQL queries and scheduled analytics rules analyse the collected security telemetry and generate alerts and incidents when defined detection conditions are satisfied.

### Security Automation

Azure Logic Apps and Microsoft Sentinel automation rules support automated incident enrichment, notification, tagging and approval-based network containment.

### Security Visualisation

Microsoft Sentinel Workbooks provide dashboards for monitoring network security activities, detected threats, attack patterns and security incidents.

For detailed architecture documentation, see the [Architecture](./01-Architecture/README.md) directory.

## Security Monitoring Workflow

```text
Authorised Security Testing Workstation
                  |
                  v
       OWASP Juice Shop Application
             TCP Port 3000
                  |
                  v
       Azure Virtual Network TAP
           Traffic Mirroring
                  |
                  v
         VXLAN Encapsulation
             UDP Port 4789
                  |
                  v
          Suricata IDS Server
             vxlan0 Interface
                  |
                  v
        Network Traffic Inspection
                  |
                  v
          Suricata EVE JSON
                  |
                  v
          Azure Monitor Agent
                  |
                  v
          Data Collection Rule
                  |
                  v
        Log Analytics Workspace
             suricata_CL
                  |
                  v
           Microsoft Sentinel
                  |
       +----------+-----------+
       |          |           |
       v          v           v
   Detection   Incident    Threat
   Engineering Investigation Hunting
       |          |           |
       +----------+-----------+
                  |
                  v
           SOAR Automation
            Azure Logic Apps
                  |
                  v
       Security Monitoring Dashboard
          Microsoft Sentinel Workbook
```

## Security Use Cases

The project evaluates the ability of the security monitoring architecture to identify suspicious network and application-layer activities.

| Use Case | Detection Objective |
|---|---|
| Network Port Scanning | Identify network reconnaissance activities targeting multiple destination ports. |
| Suspicious TCP Port 3000 Connections | Detect repeated probing of the Juice Shop application service. |
| Web Application Vulnerability Scanning | Identify automated attempts to discover application vulnerabilities. |
| SQL Injection Attempts | Identify suspicious HTTP requests associated with SQL injection patterns. |
| Cross-Site Scripting Attempts | Identify potentially malicious script injection requests. |
| Repeated Login Attempts | Identify suspicious authentication activity where sufficient application telemetry is available. |
| Directory Enumeration | Detect attempts to discover application directories and resources. |
| Suspicious HTTP Requests | Identify potentially malicious application-layer traffic patterns. |
| Malicious IP Detection | Investigate connections associated with known suspicious IP addresses. |

Each use case will be evaluated through controlled testing, telemetry analysis, detection validation and incident investigation.

## Detection Engineering Approach

A major focus of this project is developing actionable security detections rather than simply generating large volumes of security alerts.

Suricata provides signature-based network intrusion detection, while Microsoft Sentinel provides additional detection capabilities through custom KQL queries and analytics rules.

The detection engineering approach includes:

- Analysing collected Suricata security telemetry.
- Identifying relevant network and application-layer security events.
- Developing custom KQL detection queries.
- Configuring Microsoft Sentinel analytics rules.
- Mapping relevant attack behaviours to MITRE ATT&CK techniques.
- Establishing appropriate detection thresholds.
- Configuring entity mapping and incident grouping.
- Identifying and reducing false positives.
- Validating detections through controlled attack simulations.

### Application-Specific Threat Detection

A particular focus of the project is detecting suspicious activities targeting OWASP Juice Shop on TCP port 3000.

Rather than generating incidents for every scanning activity observed within the monitored network, selected detection rules are scoped to the application's destination IP address and service port.

Repeated connections targeting a single application port are distinguished from conventional multi-port scanning.

This approach demonstrates how threat detection logic can be tailored to specific assets, exposed services and security monitoring requirements while reducing unnecessary incident generation.

## Incident Investigation and Threat Hunting

Security incidents generated within Microsoft Sentinel are investigated to determine the nature, scope and potential impact of detected activities.

The investigation process includes:

- Incident triage and prioritisation.
- Security alert analysis.
- Source and destination IP investigation.
- Suricata signature analysis.
- Network connection analysis.
- Attack timeline reconstruction.
- Threat intelligence enrichment.
- True-positive and false-positive classification.
- Containment recommendations.
- Incident closure and documentation.

Proactive threat hunting is performed using KQL to investigate suspicious network behaviours that may not immediately trigger existing detection rules.

Detection of an attempted attack does not necessarily indicate successful exploitation. Additional evidence is required to establish the actual outcome of an attack.

## Security Orchestration, Automation and Response

Microsoft Sentinel automation rules and Azure Logic Apps extend the security monitoring architecture by automating selected security operations activities.

| Automation Use Case | Purpose |
|---|---|
| Incident Notification | Notify security analysts when qualifying incidents are generated. |
| Incident Enrichment | Collect additional contextual information about suspicious entities. |
| Incident Tagging | Categorise incidents according to observed security activities. |
| SOC Email Notification | Communicate relevant security incident information. |
| Approval-Based IP Blocking | Restrict confirmed suspicious source IP addresses following approval. |
| Response Validation | Confirm that the intended containment action was successfully applied. |
| Containment Rollback | Reverse containment actions when required. |

The automation workflows are designed to improve incident response efficiency while maintaining appropriate human oversight over containment actions.

## Security Monitoring and Visualisation

Microsoft Sentinel Workbooks are used to develop a centralised security monitoring dashboard providing visibility into:

- Total security alerts and incidents.
- Security alerts by severity.
- Attack trends over time.
- Top source and destination IP addresses.
- Frequently targeted destination ports.
- Network reconnaissance activities.
- Suspicious connections targeting TCP port 3000.
- Web application attack activities.
- Suricata detection signatures.
- Incident status and classification.
- Incident response metrics where sufficient data is available.

## Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure hosting |
| Azure Virtual Network | Network segmentation and connectivity |
| Network Security Groups | Network traffic filtering |
| Azure Virtual Network TAP | Network traffic mirroring |
| Ubuntu Server | Linux operating system |
| Docker | Application containerisation |
| OWASP Juice Shop | Intentionally vulnerable monitored application |
| VXLAN | Network traffic encapsulation and decapsulation |
| Suricata IDS | Network intrusion detection |
| Emerging Threats Open | Network threat detection signatures |
| tcpdump | Network packet capture and analysis |
| jq | JSON log processing |
| Azure Monitor Agent | Security telemetry collection |
| Data Collection Rules | Log collection and transformation |
| Log Analytics Workspace | Centralised security log storage |
| Microsoft Sentinel | SIEM and SOAR |
| KQL | Detection engineering and threat hunting |
| Azure Logic Apps | Security automation |
| Microsoft Sentinel Workbooks | Security monitoring and visualisation |
| Nmap | Controlled network security testing |
| OWASP ZAP | Controlled web application security testing |
| MITRE ATT&CK | Threat behaviour classification |
| GitHub | Version control and technical documentation |

## Repository Structure

| Directory | Description |
|---|---|
| [01-Architecture](./01-Architecture/README.md) | Project architecture, network topology and data flow |
| [02-Prerequisites](./02-Prerequisites/README.md) | Infrastructure, software and administrative requirements |
| [03-Azure-Infrastructure](./03-Azure-Infrastructure/README.md) | Azure infrastructure deployment |
| [04-OWASP-Juice-Shop](./04-OWASP-Juice-Shop/README.md) | Vulnerable web application deployment |
| [05-Suricata-IDS](./05-Suricata-IDS/README.md) | Network intrusion detection configuration |
| [06-VTAP-and-VXLAN](./06-VTAP-and-VXLAN/README.md) | Traffic mirroring and VXLAN implementation |
| [07-Sentinel-Log-Ingestion](./07-Sentinel-Log-Ingestion/README.md) | Security log collection and SIEM integration |
| [08-Attack-Simulations](./08-Attack-Simulations/README.md) | Controlled cybersecurity attack scenarios |
| [09-Detection-Engineering](./09-Detection-Engineering/README.md) | Custom KQL queries and analytics rules |
| [10-Incident-Investigation](./10-Incident-Investigation/README.md) | Security incident investigation |
| [11-Threat-Hunting](./11-Threat-Hunting/README.md) | Proactive security threat hunting |
| [12-SOAR-Automation](./12-SOAR-Automation/README.md) | Automated security incident response |
| [13-Sentinel-Workbooks](./13-Sentinel-Workbooks/README.md) | Security monitoring dashboards |
| [14-Troubleshooting](./14-Troubleshooting/README.md) | Technical challenges and remediation |
| [15-Screenshots-and-Evidence](./15-Screenshots-and-Evidence/README.md) | Implementation evidence |
| [16-Lessons-Learned](./16-Lessons-Learned/README.md) | Technical findings and future improvements |
| [17-References](./17-References/README.md) | Official technical documentation |

## Technical Skills Demonstrated

The project is designed to demonstrate practical capabilities across the following cybersecurity domains:

### Cloud Security Engineering

- Azure infrastructure deployment.
- Cloud network security.
- Network segmentation.
- Network traffic mirroring.

### Network Security Engineering

- Network intrusion detection.
- VXLAN configuration.
- Network packet analysis.
- Suricata administration.
- Signature-based threat detection.

### SIEM and Detection Engineering

- Microsoft Sentinel implementation.
- Custom security log ingestion.
- KQL query development.
- Analytics rule configuration.
- Detection validation and tuning.
- False-positive reduction.

### Security Operations

- Security incident triage.
- Incident investigation.
- Threat intelligence analysis.
- Proactive threat hunting.
- Incident response and documentation.

### Security Automation

- Azure Logic Apps.
- Microsoft Sentinel automation rules.
- Automated incident enrichment.
- Approval-based containment.
- Response validation and rollback.

## Expected Project Outcomes

Upon successful implementation and validation, the project is expected to deliver:

- A functional Azure-based security monitoring environment.
- Independent network traffic inspection using Suricata IDS.
- Centralised network security telemetry within Microsoft Sentinel.
- Validated custom threat detection use cases.
- Actionable security analytics rules with reduced alert noise.
- Documented security incident investigations.
- Reusable threat hunting queries.
- Automated security incident notification and enrichment.
- Approval-based incident containment workflows.
- A centralised security monitoring dashboard.
- Reproducible implementation documentation and supporting evidence.

## Project Scope and Limitations

The project focuses primarily on network-based threat detection and security monitoring of a cloud-hosted web application.

Microsoft Security Copilot, Active Directory monitoring and Endpoint Detection and Response (EDR) solutions are excluded from the project scope.

Azure Virtual Network TAP compatibility and regional availability must be validated before deployment.

Detection capabilities depend on the availability and quality of collected network and application telemetry. Not every attack simulation will necessarily generate a Suricata alert or Microsoft Sentinel incident.

Actual implementation results and supporting evidence will be documented within the corresponding project directories.

## Project Status

In Progress

The project builds on a previous hands-on implementation involving Azure Virtual Network TAP, Suricata IDS, VXLAN and Microsoft Sentinel.

The current implementation focuses on extending these capabilities through structured detection engineering, incident investigation, threat hunting, security automation and comprehensive technical documentation.

## Security Disclaimer

This project is developed exclusively for educational purposes, cybersecurity engineering practice and authorised security testing.

All attack simulations are restricted to the authorised lab environment.

OWASP Juice Shop must not be exposed to unrestricted internet access.

Credentials, authentication tokens, subscription identifiers and sensitive infrastructure information must be removed from publicly accessible documentation.

## References

Official technical documentation and resources used throughout this project are available in the [References](./17-References/README.md) directory.

## License

This project's original material is licensed under the MIT License. Third-party software and detection rules retain their respective licences.

See the [LICENSE](./LICENSE) file for details.
