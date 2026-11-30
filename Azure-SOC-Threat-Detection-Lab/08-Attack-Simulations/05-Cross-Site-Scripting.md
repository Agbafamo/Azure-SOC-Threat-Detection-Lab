# Cross-site scripting attempts

## Objective
Assess visibility and detection quality for this authorised lab scenario.

## MITRE ATT&CK
T1190 (context dependent). This mapping is provisional and depends on observed behaviour and adversary context.

## Tool
Juice Shop training challenge / ZAP.

## Procedure
1. Confirm the target is the private lab application and document scope.
2. Record UTC start time and a normal traffic baseline.
3. Complete an authorised XSS training challenge in the isolated app and correlate the request with telemetry.
4. Record end time, inspect local EVE events and query the workspace.
5. Compare with [SOC-005](../09-Detection-Engineering/Analytics-Rules/SOC-005.md).

## Expected telemetry
HTTP and possible XSS signatures; client-side execution is not proven by IDS.

## Validation and response
Correlate source, destination, timestamps, flow ID and signature if available. Check whether an alert and incident were created; record absence or false positives. Investigate before containment; do not automatically block solely because of a signature.

## Actual results
Pending practical validation. Record test timestamp, evidence filename, event count, incident ID, classification and limitations.
