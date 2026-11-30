# Repeated TCP 3000 probing

## Objective
Assess visibility and detection quality for this authorised lab scenario.

## MITRE ATT&CK
T1046 (context dependent). This mapping is provisional and depends on observed behaviour and adversary context.

## Tool
Nmap or approved test client.

## Procedure
1. Confirm the target is the private lab application and document scope.
2. Record UTC start time and a normal traffic baseline.
3. Generate repeated separate connection attempts to the private Juice Shop service, using a bounded test window.
4. Record end time, inspect local EVE events and query the workspace.
5. Compare with [SOC-002](../09-Detection-Engineering/Analytics-Rules/SOC-002.md).

## Expected telemetry
Repeated distinct flows to TCP 3000; not conventional multi-port scanning.

## Validation and response
Correlate source, destination, timestamps, flow ID and signature if available. Check whether an alert and incident were created; record absence or false positives. Investigate before containment; do not automatically block solely because of a signature.

## Actual results
Pending practical validation. Record test timestamp, evidence filename, event count, incident ID, classification and limitations.
