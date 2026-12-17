# SQL injection attempts

## Objective

Assess visibility and detection quality for this authorised lab scenario.

## MITRE ATT&CK

T1190 (if exploitation context applies). This mapping is provisional and depends on observed behaviour and adversary context.

## Tool

Python 3 HTTP request (controlled SQL-related input test).

## Procedure

1. Confirm the target is the private lab application and document scope.
2. Record UTC start time and a normal traffic baseline.
3. Submit a controlled login request containing a single-quote input and invalid credentials to the Juice Shop login endpoint.
4. Record the HTTP response, inspect local EVE events and query the workspace.
5. Compare with [SOC-004](../09-Detection-Engineering/Analytics-Rules/SOC-004.md).

## Expected telemetry

HTTP request events and possible SQL injection signatures; no guaranteed alert.

## Validation and response

Correlate source, destination, timestamps, flow ID and signature if available. Check whether an alert and incident were created; record absence or false positives. Investigate before containment; do not automatically block solely because of a signature.

## Actual results

On 14 December 2026 at approximately 10:18:32 UTC, a controlled HTTP POST request was sent from the scanner VM (10.0.2.5) to the Juice Shop login endpoint (10.0.1.4:3000/rest/user/login). The email field contained a single-quote character, and an invalid password was supplied.

The application returned HTTP 500 (Internal Server Error).

Suricata recorded two events associated with the request:

- HTTP event.
- Fileinfo event.

Both events identified the source as 10.0.2.5, the destination as 10.0.1.4, and the destination port as 3000. No corresponding Suricata alert was generated.

Both events were successfully ingested into Microsoft Sentinel. No matching Sentinel incident was created.

Classification: The controlled SQL-related input test was successfully observed through Suricata HTTP and fileinfo telemetry and ingested into Sentinel. However, no corresponding Suricata alert or Sentinel incident was generated.

Limitations: The HTTP 500 response indicates an application error but does not establish successful SQL injection or database compromise. The test used a single-quote input with invalid credentials and did not attempt data extraction or authentication bypass.
