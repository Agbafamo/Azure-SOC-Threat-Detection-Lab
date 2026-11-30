# Network port scanning

## Objective
Assess visibility and detection quality for this authorised lab scenario.

## MITRE ATT&CK
T1046. This mapping is provisional and depends on observed behaviour and adversary context.

## Tool
Nmap.

## Procedure
1. Confirm the target is the private lab application and document scope.
2. Record UTC start time and a normal traffic baseline.
3. Run a small authorised scan of several approved ports on the private Juice Shop VM.
4. Record end time, inspect local EVE events and query the workspace.
5. Compare with [SOC-001](../09-Detection-Engineering/Analytics-Rules/SOC-001.md).

## Expected telemetry
Distinct destination ports from one source; scan signature may fire.

## Validation and response
Correlate source, destination, timestamps, flow ID and signature if available. Check whether an alert and incident were created; record absence or false positives. Investigate before containment; do not automatically block solely because of a signature.

## Actual results
Pending practical validation. Record test timestamp, evidence filename, event count, incident ID, classification and limitations.
