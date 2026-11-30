# Architecture

## Overview
Two Ubuntu VMs in separate subnets: application and monitoring. The sensor is passive; it does not sit inline and cannot itself block traffic. The DCR controls collection and routing, not detection.

## Data flow
Authorised test client → Juice Shop NIC → VTAP → VXLAN receiver → Suricata → EVE JSON → AMA/DCR → Log Analytics → Sentinel → investigation, workbook and Logic Apps.

![Architecture](architecture.svg)

## Design decisions
Use private IPs, restricted NSGs and secure administration. Proposed addressing is 10.10.0.0/16, application subnet 10.10.1.0/24, sensor subnet 10.10.2.0/24. Example application IP 10.10.1.4; sensor IP 10.10.2.4. Confirm actual addresses and VNI before deployment. VTAP availability, eligible VM SKUs and compatibility with a standalone Linux collector are deployment gates.

## Validation
Capture an approved request at the sensor, correlate its timestamp with an EVE record and a Sentinel query result. Record each result separately.

## Evidence
Add a sanitised actual network diagram and resource inventory after deployment.
