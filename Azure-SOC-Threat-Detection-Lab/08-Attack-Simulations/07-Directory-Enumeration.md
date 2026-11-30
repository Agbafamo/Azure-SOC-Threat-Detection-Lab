# Web directory enumeration

## Objective
Assess visibility and detection quality for this authorised lab scenario.

## MITRE ATT&CK
T1595 (context dependent). This mapping is provisional and depends on observed behaviour and adversary context.

## Tool
ZAP.

## Procedure
1. Confirm the target is the private lab application and document scope.
2. Record UTC start time and a normal traffic baseline.
3. Use the scoped application discovery feature against the lab and observe requests for multiple distinct paths.
4. Record end time, inspect local EVE events and query the workspace.
5. Compare with [SOC-007](../09-Detection-Engineering/Analytics-Rules/SOC-007.md).

## Expected telemetry
Multiple URL paths; normal browsing may resemble discovery.

## Validation and response
Correlate source, destination, timestamps, flow ID and signature if available. Check whether an alert and incident were created; record absence or false positives. Investigate before containment; do not automatically block solely because of a signature.

## Actual results
Pending practical validation. Record test timestamp, evidence filename, event count, incident ID, classification and limitations.
