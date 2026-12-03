# Lab Architecture

## Architecture Overview

The Azure SOC Threat Detection Lab adopts an out-of-band network security monitoring architecture, where the monitored application and the intrusion detection system operate on separate virtual machines within Microsoft Azure.

The architecture consists of two Ubuntu virtual machines deployed within the same Azure Virtual Network but in separate subnets. One virtual machine hosts OWASP Juice Shop, while the other hosts Suricata IDS and Azure Monitor Agent.

Azure Virtual Network TAP (VTAP) mirrors eligible network traffic from the Juice Shop virtual machine to the Suricata monitoring server. The mirrored traffic is transported using VXLAN encapsulation and decapsulated on the monitoring server through a dedicated virtual network interface named `vxlan0`.

Suricata inspects the decapsulated network traffic and generates structured security telemetry, which is collected by Azure Monitor Agent and forwarded to a Log Analytics Workspace according to a configured Data Collection Rule.

Microsoft Sentinel analyses the collected security telemetry to identify suspicious activities, generate security alerts and incidents, support incident investigation and enable proactive threat hunting.

Azure Logic Apps extends the architecture by providing automated incident notification, enrichment and approval-based containment, while Microsoft Sentinel Workbooks provide centralised security monitoring and visualisation.

## Architecture Diagram

![Azure SOC Threat Detection Lab Architecture](./Azure-SOC-Lab-Architecture.jpeg)

[View Editable Architecture Diagram](./Azure-SOC-Lab-Architecture.drawio)

## Architecture Components

### 1. Azure Virtual Network

The Azure Virtual Network provides the underlying network infrastructure that enables communication between the application and monitoring virtual machines.

The virtual network is divided into two separate subnets:

- **Application Subnet:** Hosts the OWASP Juice Shop virtual machine.
- **Monitoring Subnet:** Hosts the Suricata IDS virtual machine.

Separating the workloads into different subnets allows independent network security policies to be applied to each environment while maintaining the connectivity required for security monitoring.

Network Security Groups are associated with the workloads to restrict administrative access, application traffic and other permitted network communication.

### 2. Application Server — OWASP Juice Shop

The application server represents the workload being monitored within the security architecture.

OWASP Juice Shop is deployed as a Docker container on an Ubuntu virtual machine and operates on TCP port 3000.

The application provides an intentionally vulnerable environment for generating normal and suspicious network activities through controlled security testing.

The network interface associated with this virtual machine serves as the traffic source for Azure Virtual Network TAP.

Suricata is not installed directly on the application server. Instead, network inspection is performed independently on the dedicated monitoring server.

### 3. Azure Virtual Network TAP

Azure Virtual Network TAP serves as the connection between the application workload and the network monitoring infrastructure.

Its primary responsibility is to create a copy of eligible network traffic associated with the Juice Shop virtual machine's network interface and deliver the mirrored traffic to the Suricata monitoring server.

The original network traffic continues to its intended destination without passing through Suricata.

This allows the intrusion detection system to monitor application traffic without being positioned directly in the application's communication path.

This architectural approach is referred to as out-of-band network monitoring.

### 4. VXLAN Traffic Encapsulation and Decapsulation

The mirrored network traffic is transported to the monitoring virtual machine using Virtual Extensible Local Area Network (VXLAN) encapsulation.

The monitoring server receives the encapsulated packets through its physical network interface over UDP port 4789.

A dedicated Linux VXLAN interface named `vxlan0` is responsible for decapsulating the received traffic and exposing the original network packets for inspection.

The architecture uses the following VXLAN configuration, subject to validation:

| Component | Configuration |
|---|---|
| Physical Network Interface | `eth0` |
| Virtual Network Interface | `vxlan0` |
| VXLAN Network Identifier | 27 |
| Transport Protocol | UDP |
| Destination Port | 4789 |
| Persistence Mechanism | systemd |

A persistent systemd service ensures that the VXLAN interface is recreated following a virtual machine restart.

This supports the continued availability of the network monitoring interface.

### 5. Security Monitoring Server — Suricata IDS

The security monitoring server is responsible for inspecting mirrored network traffic and identifying potentially malicious activities.

Suricata operates as a passive Network Intrusion Detection System and monitors the decapsulated network traffic available on the `vxlan0` interface.

The Suricata detection engine performs several functions:

- Network packet decoding.
- Network flow tracking.
- TCP stream reassembly.
- Application-layer protocol identification.
- Detection signature matching.
- Security alert generation.

Suricata evaluates observed network activities against configured detection signatures, including Emerging Threats Open rules and custom detection rules.

When network traffic satisfies a detection signature, Suricata generates a corresponding security alert.

Suricata also supports the generation of additional network telemetry, including HTTP events, network flows, DNS events and TLS metadata, depending on its configuration.

The generated security events are recorded in structured EVE JSON format within:

`/var/log/suricata/eve.json`

Because Suricata operates in passive IDS mode, it can detect suspicious network activities but cannot directly block the original application traffic.

### 6. Azure Monitor Agent

Azure Monitor Agent operates on the Suricata virtual machine and serves as the connection between the network intrusion detection system and the Azure Monitor ingestion infrastructure.

Its responsibility is to collect security telemetry generated by Suricata and securely transmit the collected data to Azure Monitor.

This eliminates the need to manually transfer security log files from the monitoring server to the central security analytics platform.

### 7. Data Collection Rule

The Data Collection Rule defines how Suricata security telemetry is collected, processed and routed.

The DCR specifies:

- The security log source.
- The location of the log files.
- The incoming data structure.
- Required data transformations.
- The destination Log Analytics Workspace.
- The destination custom log table.

The Data Collection Rule is associated with the Suricata virtual machine, enabling Azure Monitor Agent to retrieve and apply the required collection configuration.

The DCR is responsible for telemetry collection and transformation rather than threat detection.

### 8. Log Analytics Workspace

The Log Analytics Workspace provides centralised storage for the security telemetry collected from Suricata.

A dedicated custom table named `suricata_CL` is used to store network security events.

The collected telemetry may include information such as:

- Event timestamps.
- Source and destination IP addresses.
- Source and destination ports.
- Network protocols.
- Application-layer protocols.
- Suricata detection signatures.
- Security alert categories.
- Alert severity.
- Network flow identifiers.

The workspace enables security telemetry to be queried and analysed using Kusto Query Language (KQL).

Microsoft Sentinel is enabled on the workspace to provide centralised security operations capabilities.

### 9. Microsoft Sentinel

Microsoft Sentinel serves as the central Security Information and Event Management (SIEM) platform within the architecture.

Microsoft Sentinel analyses the security telemetry stored in the Log Analytics Workspace to identify suspicious network and application-layer activities.

Custom KQL queries are used to analyse network connections, security alerts, intrusion detection signatures and other available network telemetry.

These queries are implemented as scheduled analytics rules that generate security alerts and incidents when defined detection conditions are satisfied.

The platform provides capabilities for:

- Threat detection.
- Security event correlation.
- Detection engineering.
- Security incident management.
- Incident investigation.
- Entity investigation.
- Threat intelligence enrichment.
- Proactive threat hunting.

A key architectural objective is to transform raw network security telemetry into actionable security incidents rather than generate incidents for every observed network event.

Detection rules are therefore designed around specific security behaviours, monitored assets and application services, including suspicious activities targeting OWASP Juice Shop on TCP port 3000.

### 10. Azure Logic Apps — SOAR

Azure Logic Apps provides the Security Orchestration, Automation and Response layer of the architecture.

Microsoft Sentinel automation rules trigger configured Logic Apps playbooks when qualifying security incidents are generated.

The playbooks are designed to perform activities such as:

- Retrieving security incident information.
- Extracting suspicious IP address entities.
- Enriching incidents with additional security context.
- Tagging security incidents.
- Sending notifications to SOC analysts.
- Requesting containment approval.
- Applying authorised network containment actions.
- Updating incident records.
- Reversing containment actions when required.

Unlike Suricata, which operates as a passive detection system, the automation layer can initiate approved modifications to the application Network Security Group to restrict suspicious source IP addresses.

This creates a separation between threat detection and active containment.

Containment actions require approval and appropriate Azure permissions to reduce the risk of unintended network disruption.

### 11. Microsoft Sentinel Workbooks

Microsoft Sentinel Workbooks provide the security monitoring and visualisation layer of the architecture.

The workbooks query security telemetry and incident information to provide a consolidated view of network security activities and SOC operations.

The visualisation layer provides visibility into:

- Network security alerts.
- Security incidents.
- Attack trends.
- Frequently targeted destination ports.
- Suspicious source IP addresses.
- Suricata detection signatures.
- Web application attack activities.
- Incident severity, status and classification.

Workbooks operate independently of the automated response workflow and provide visibility into available security data without requiring a security incident or playbook execution.

## End-to-End Architecture Data Flow

The interaction between the architecture components follows the sequence below:

1. An authorised security testing workstation generates network traffic targeting OWASP Juice Shop.

2. The Juice Shop virtual machine receives and processes the application traffic.

3. Azure Virtual Network TAP creates a mirrored copy of eligible traffic associated with the application network interface.

4. The mirrored traffic is delivered to the Suricata monitoring virtual machine using VXLAN encapsulation over UDP port 4789.

5. The `vxlan0` interface decapsulates the mirrored packets.

6. Suricata inspects the original network packets and evaluates them against configured detection signatures.

7. Suricata generates structured security telemetry in EVE JSON format.

8. Azure Monitor Agent collects the configured security logs.

9. The Azure Monitor ingestion pipeline processes and routes the telemetry according to the Data Collection Rule.

10. The collected security telemetry is stored within the `suricata_CL` custom table.

11. Microsoft Sentinel analyses the collected telemetry using KQL and scheduled analytics rules.

12. Security alerts and incidents are generated when configured detection conditions are satisfied.

13. SOC analysts investigate the generated incidents and conduct proactive threat hunting.

14. Microsoft Sentinel automation rules trigger configured Azure Logic Apps playbooks for qualifying incidents.

15. Approved containment actions are applied where necessary.

16. Microsoft Sentinel Workbooks visualise available network security telemetry and incident information.

## Architecture Communication Flow

The architecture consists of four primary communication paths.

| Communication Path | Source | Destination | Purpose |
|---|---|---|---|
| Application Traffic | Authorised Testing Workstation | OWASP Juice Shop | Application access and controlled security testing |
| Mirrored Traffic | Juice Shop Network Interface | Suricata Monitoring Server | Independent network traffic inspection |
| Security Telemetry | Suricata Monitoring Server | Azure Monitor and Log Analytics | Centralised security log collection |
| Incident Response | Microsoft Sentinel and Logic Apps | Application NSG | Authorised security containment |

## Architecture Design Rationale

### Separation of Application and Monitoring Workloads

Deploying the application and intrusion detection system on separate virtual machines establishes independent security monitoring and reduces reliance on the monitored application server for network inspection.

### Out-of-Band Network Monitoring

Azure Virtual Network TAP enables Suricata to inspect mirrored network traffic without placing the intrusion detection system directly in the application's communication path.

This reduces the risk of monitoring system failures directly interrupting application connectivity.

### Centralised Security Analytics

Integrating Suricata with Microsoft Sentinel enables network security telemetry to be stored, correlated and analysed within a central security operations platform.

This extends the capabilities of traditional signature-based intrusion detection through custom detection engineering, incident investigation and threat hunting.

### Separation of Detection and Response

Suricata and Microsoft Sentinel are responsible for identifying suspicious activities, while Azure Logic Apps and Network Security Groups provide controlled response and containment capabilities.

This separation ensures that security detections do not automatically result in potentially disruptive network modifications.

### Independent Security Visualisation

Microsoft Sentinel Workbooks provide continuous visibility into available security telemetry and operational activities independently of the detection and response workflows.

## Architecture Limitations

The architecture has the following limitations:

- Azure Virtual Network TAP deployment depends on supported regions and virtual machine configurations.
- Integration with a standalone Suricata monitoring server requires practical validation.
- Suricata operates as a passive IDS and cannot directly prevent network attacks.
- Encrypted network traffic may limit application-layer inspection.
- Signature-based detection may not identify every suspicious network activity.
- Application authentication logs may be required to confirm authentication outcomes.
- Security detection depends on the completeness and quality of collected telemetry.
- The single Suricata monitoring server represents a potential single point of failure.
- Scheduled analytics rules and log ingestion may introduce detection latency.

Microsoft Security Copilot is excluded from this architecture.

## Conclusion

The architecture establishes an end-to-end cloud-based security monitoring pipeline that integrates independent network traffic inspection, intrusion detection, centralised security analytics, incident investigation and automated security response.

By combining Azure Virtual Network TAP, VXLAN, Suricata IDS, Azure Monitor and Microsoft Sentinel, the architecture demonstrates how network traffic originating from a cloud-hosted application can be transformed into actionable security intelligence.

The separation of application hosting, network monitoring, security analytics and incident response establishes a modular architecture that supports detection engineering, proactive threat hunting and controlled security containment.

The architecture represents the intended design of the lab. Actual component configurations, connectivity, telemetry ingestion and detection outcomes are documented following implementation and validation.

---
