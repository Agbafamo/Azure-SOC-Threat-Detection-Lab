# Cross-site scripting attempts

## Objective

Assess visibility and detection quality for this authorised lab scenario.

## MITRE ATT&CK

T1190 (context dependent). This mapping is provisional and depends on observed behaviour and adversary context.

## Tool

Python 3 HTTP request (controlled, non-executable HTML marker test).

## Procedure

1. Confirm the target is the private lab application and document scope.
2. Record UTC start time and a normal traffic baseline.
3. Submit a controlled HTTP GET request containing a non-executable HTML marker to the Juice Shop application.
4. Record end time, inspect local EVE events and query the workspace.
5. Compare with [SOC-005](../09-Detection-Engineering/Analytics-Rules/SOC-005.md).

## Expected telemetry

HTTP and possible XSS-related signatures; client-side execution is not proven by IDS.

## Validation and response

Correlate source, destination, timestamps, flow ID and signature if available. Check whether an alert and incident were created; record absence or false positives. Investigate before containment; do not automatically block solely because of a signature.

## Actual results

On 14 December 2026 at approximately 10:49:03 UTC, a controlled HTTP GET request was sent from the scanner VM (10.0.2.5) to the Juice Shop application (10.0.1.4:3000).

The request included the non-executable HTML marker `<xss-probe>` as a URL query parameter.

The application returned HTTP 200 with a content type of `text/html; charset=UTF-8`. The marker was not found in the returned response.

Suricata recorded one HTTP event with the following details:

- Source IP: 10.0.2.5
- Destination IP: 10.0.1.4
- Destination port: 3000
- HTTP method: GET
- URL: `/?q=%3Cxss-probe%3E`

No corresponding Suricata alert was generated.

The HTTP event was successfully ingested into Microsoft Sentinel. The alert-only Sentinel query returned no matching records.

Classification: The controlled XSS-style input request was successfully observed by Suricata and ingested into Sentinel. No corresponding Suricata alert was generated.

Limitations: The test used a non-executable HTML marker and did not execute JavaScript or establish an exploitable XSS vulnerability. The absence of an alert does not establish that the application is protected against XSS.
