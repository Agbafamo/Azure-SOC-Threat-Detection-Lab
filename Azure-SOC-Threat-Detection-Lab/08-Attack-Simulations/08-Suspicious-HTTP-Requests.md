# Suspicious HTTP requests

## Objective
Assess visibility and detection quality for this authorised lab scenario.

## MITRE ATT&CK
Context dependent. This mapping is provisional and depends on observed behaviour and adversary context.

## Tool
Browser / ZAP.

## Procedure
1. Confirm the target is the private lab application and document scope.
2. Record UTC start time and a normal traffic baseline.
3. Replay a small set of approved lab requests from the training environment and compare against a normal baseline.
4. Record end time, inspect local EVE events and query the workspace.
5. Compare with [SOC-008](../09-Detection-Engineering/Analytics-Rules/SOC-008.md).

## Expected telemetry
HTTP metadata or rule matches; classification requires investigation.

## Validation and response
Correlate source, destination, timestamps, flow ID and signature if available. Check whether an alert and incident were created; record absence or false positives. Investigate before containment; do not automatically block solely because of a signature.

## Actual results
Pending practical validation. Record test timestamp, evidence filename, event count, incident ID, classification and limitations.
