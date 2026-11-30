# Repeated login attempts

## Objective
Assess visibility and detection quality for this authorised lab scenario.

## MITRE ATT&CK
T1110 (if guessing behaviour is established). This mapping is provisional and depends on observed behaviour and adversary context.

## Tool
Browser / approved test account.

## Procedure
1. Confirm the target is the private lab application and document scope.
2. Record UTC start time and a normal traffic baseline.
3. Use a dedicated lab test account and a small number of deliberate unsuccessful attempts; record app-side outcomes.
4. Record end time, inspect local EVE events and query the workspace.
5. Compare with [SOC-006](../09-Detection-Engineering/Analytics-Rules/SOC-006.md).

## Expected telemetry
HTTP authentication traffic; application logs required to establish failed authentication.

## Validation and response
Correlate source, destination, timestamps, flow ID and signature if available. Check whether an alert and incident were created; record absence or false positives. Investigate before containment; do not automatically block solely because of a signature.

## Actual results
Pending practical validation. Record test timestamp, evidence filename, event count, incident ID, classification and limitations.
