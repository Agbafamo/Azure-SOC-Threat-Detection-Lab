# Incident triage

**Status:** Completed – implementation and validation successful.

## Objective

Configure and validate a Microsoft Sentinel scheduled analytics rule to detect Suricata alerts from the Azure SOC lab and generate an incident for investigation.

## Configuration or findings

- Created the scheduled analytics rule `Suricata Alerts - SOC Lab Investigation`.
- Configured a 14-day query period and 1-hour query frequency.
- Detection targeted the Suricata signature `LAB TEST: HTTP HEAD request to Juice Shop` (SID 1000001).
- Sentinel generated a Medium-severity alert containing five matching Suricata records.
- The five events represented HTTP HEAD requests to the Juice Shop root path (`/`), all returning HTTP 200.
- Three requests originated from the SOC scanner VM (`10.0.2.5`), while two originated from the Suricata IDS VM (`10.0.2.4`).
- The purpose of the two IDS-originated requests was not independently established.
- No confirmed exploitation or compromise was identified.

## Validation and evidence

- Confirmed Suricata alert ingestion in the `suricata_CL` table.
- Verified five matching records using KQL.
- Correlated the alert records with their corresponding HTTP events using Flow IDs.
- Confirmed successful Sentinel alert generation:
  - Alert severity: Medium
  - Alert status: New
  - Matched records: 5
  - Alert generation status: `Full alert created`
- Documented the investigation in `incident-report-template.md`.

## References

- `incident-report-template.md`
- Microsoft Sentinel – `Suricata Alerts - SOC Lab Investigation`
- Log Analytics workspace – `azure-soc-lab-law`
- Custom table – `suricata_CL`
