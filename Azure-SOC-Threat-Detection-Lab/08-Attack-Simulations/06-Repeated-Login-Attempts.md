# Repeated login attempts

## Objective
Assess visibility and detection quality for this authorised lab scenario.

## MITRE ATT&CK
T1110 (if guessing behaviour is established). This mapping is provisional and depends on observed behaviour and adversary context.

## Tool
Python 3 HTTP requests from the `vm-soc-scanner` VM against the private Juice Shop application.

## Procedure
1. Confirmed the target was the private lab application at `http://10.0.1.4:3000`.
2. Recorded the UTC start time and Suricata pre-test baseline.
3. Sent five deliberate unsuccessful login attempts using invalid credentials to the Juice Shop login endpoint (`/rest/user/login`), with a two-second interval between requests.
4. Recorded the application responses and UTC end time.
5. Inspected local Suricata EVE logs and queried the Sentinel workspace for matching HTTP and alert events.
6. Compared the results with [SOC-006](../09-Detection-Engineering/Analytics-Rules/SOC-006.md).

## Expected telemetry
HTTP authentication traffic; application logs required to establish failed authentication.

## Validation and response
Correlated source and destination IP addresses, timestamps, destination port, HTTP method, endpoint and response status. Checked whether Suricata generated an alert and whether a Sentinel incident was created. No automatic containment was performed.

## Actual results

**Test date:** 14 December 2026

**Test window (UTC):** 11:26:34.283 – 11:26:44.402

**Source IP:** `10.0.2.5` (vm-soc-scanner)

**Destination IP:** `10.0.1.4` (vm-juice-shop)

**Destination port:** `3000`

**Endpoint:** `POST /rest/user/login`

**Test activity:** Five deliberate unsuccessful login attempts using invalid credentials.

**Application responses:** All five requests returned HTTP `401 Unauthorized`.

**Suricata results:**
- Five HTTP events recorded in `/var/log/suricata/eve.json`.
- All five events contained the expected source IP, destination IP, endpoint and HTTP 401 response status.
- No corresponding Suricata alert was generated.

**Microsoft Sentinel results:**
- All five HTTP events were successfully ingested into `suricata_CL`.
- The alert-only query returned no matching records.
- No Sentinel incident was created during the test window.

**Evidence files:**
1. `P8-06-01_Suricata-Pre-Test-Baseline.png`
2. `P8-06-02_Test-Account-Login-Attempts.png`
3. `P8-06-03_Suricata-Login-Attempt-Telemetry.png`
4. `P8-06-04_Sentinel-Login-Telemetry.png`
5. `P8-06-05_Sentinel-Login-Alert-Check.png`
6. `P8-06-06_Sentinel-Incident-Check.png`

**Classification:** Repeated unsuccessful login requests were observed by Suricata and successfully ingested into Microsoft Sentinel. However, no detection alert or Sentinel incident was generated.

**Limitations:** The HTTP 401 responses establish unsuccessful authentication attempts, but five attempts alone do not establish a sustained brute-force attack. Application-side authentication logs would provide stronger evidence of failed-login activity. No successful authentication or account compromise was demonstrated.
