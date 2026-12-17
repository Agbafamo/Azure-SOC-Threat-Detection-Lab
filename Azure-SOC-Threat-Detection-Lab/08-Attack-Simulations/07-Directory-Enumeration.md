# Web directory enumeration

## Objective

Assess visibility and detection quality for this authorised lab scenario.

## MITRE ATT&CK

T1595 (context dependent). This mapping is provisional and depends on observed behaviour and adversary context. The activity performed was scoped web application spidering and resource discovery; it does not independently establish brute-force directory enumeration or adversary reconnaissance.

## Tool

OWASP ZAP 2.17.1.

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

**Test date:** December 14, 2026.

**Target:** `http://10.0.1.4:3000`

**Scanner:** `10.0.2.5`

**Tool:** OWASP ZAP 2.17.1 (Spider).

**Scope:** Existing `JuiceShop-Lab` context, restricted to the Juice Shop application.

**Baseline:**
- Baseline recorded at 13:53:18 UTC.
- TCP SYN: 34.
- TCP SYN-ACK: 28.
- TCP RST: 12.
- Cumulative Suricata alerts: 8.
- HTTP application-layer flows: 28.
- HTTP application-layer transactions: 107.
- Failed UDP flows: 9.

**ZAP discovery results:**
- Spider scan completed successfully (100%).
- Total discovered URLs: 819.
- Unique discovered URLs: 819.
- The discovered resources included application paths and files under `/ftp/`.
- The 819 URLs represent discovered resources, not 819 unique directories or confirmed vulnerabilities.

**Suricata telemetry:**
- First observed HTTP event: 14:02:34.387195 UTC.
- Last observed HTTP event: 14:02:52.901856 UTC.
- Total HTTP events: 819.
- Unique URLs: 819.
- HTTP method: GET.
- Observed status codes: 200, 301, 403, and unavailable/null values.
- Suricata alert events: 0.
- Source IP: `10.0.2.5`.
- Destination IP: `10.0.1.4`.
- Destination port: `3000`.

**Microsoft Sentinel validation:**
- Total matching HTTP events ingested: 819.
- Unique URLs: 819.
- HTTP method: GET.
- Observed status codes: 200, 301, 403, and empty values.
- All 819 matching Suricata HTTP events were successfully ingested.
- Alert-only query returned no results.
- No corresponding Sentinel incident was identified.

**Detection classification:**

Scoped web application discovery was observed by Suricata and successfully ingested into Microsoft Sentinel. However, no corresponding Suricata alert or Sentinel incident was generated. The activity was visible in network telemetry but did not produce a detection alert or incident during this test.

**Limitations:**
- ZAP Spider discovers linked application resources; this test does not establish successful brute-force directory enumeration or exploitation.
- The discovered URL count does not represent the number of unique directories or vulnerabilities.
- No successful exploitation or compromise was demonstrated.
- The absence of alerts does not establish that all forms of web discovery would go undetected.
- MITRE ATT&CK T1595 remains a contextual mapping rather than a confirmed technique based solely on this test.

**Evidence:**
1. `P8-07-01_Suricata-Pre-Test-Baseline.png`
2. `P8-07-02_ZAP-Web-Directory-Discovery-Results.png`
3. `P8-07-03_Suricata-Web-Discovery-Telemetry.png`
4. `P8-07-04_Sentinel-Web-Discovery-Telemetry.png`
5. `P8-07-05_Sentinel-Web-Discovery-Alert-Check.png`
6. `P8-07-06_Sentinel-Incident-Check.png`

**Incident ID:** None. No corresponding incident was generated.
