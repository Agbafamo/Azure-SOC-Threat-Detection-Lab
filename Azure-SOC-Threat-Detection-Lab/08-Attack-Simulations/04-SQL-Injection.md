# SQL injection attempts

## Objective
Assess visibility and detection quality for this authorised lab scenario.

## MITRE ATT&CK
T1190 (if exploitation context applies). This mapping is provisional and depends on observed behaviour and adversary context.

## Tool
Juice Shop training challenge / ZAP.

## Procedure
1. Confirm the target is the private lab application and document scope.
2. Record UTC start time and a normal traffic baseline.
3. Use the built-in SQL injection training challenge in the isolated app; capture timestamps and inspect alerts.
4. Record end time, inspect local EVE events and query the workspace.
5. Compare with [SOC-004](../09-Detection-Engineering/Analytics-Rules/SOC-004.md).

## Expected telemetry
HTTP and possible SQL injection signatures; no guaranteed alert.

## Validation and response
Correlate source, destination, timestamps, flow ID and signature if available. Check whether an alert and incident were created; record absence or false positives. Investigate before containment; do not automatically block solely because of a signature.

## Actual results
Pending practical validation. Record test timestamp, evidence filename, event count, incident ID, classification and limitations.
