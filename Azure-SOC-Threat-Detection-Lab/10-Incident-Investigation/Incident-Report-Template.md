# Incident report

- Incident ID: Sentinel Incident #1; SystemAlertId: `3a86b5d8-b84b-d6f6-bd9f-d56af3cf5a98`
- Analyst: Student SOC Analyst
- UTC start/end: 2026-12-08 15:52:17 UTC – 2026-12-14 10:02:27 UTC
- Detection rule and severity: `Suricata Alerts - SOC Lab Investigation` – Medium (Microsoft Sentinel). The underlying Suricata signature was `LAB TEST: HTTP HEAD request to Juice Shop` (SID 1000001, Suricata severity 3).
- Source/destination entities: Source IPs: `10.0.2.4` (Suricata IDS VM) and `10.0.2.5` (SOC scanner VM). Destination IP: `10.0.1.4` (OWASP Juice Shop VM), HTTP port 3000.
- Evidence and queries:
  - Microsoft Sentinel generated the scheduled analytics alert successfully. Alert generation status: `Full alert created`.
  - Five Suricata alert records matched the analytics rule over the 14-day query period.
  - The five matching records were associated with HTTP HEAD requests to `/`, using `curl/7.81.0`, with HTTP status 200.
  - Three requests originated from the SOC scanner VM (`10.0.2.5`); two originated from the Suricata IDS VM (`10.0.2.4`). The precise reason for the two IDS-originated requests was not independently established.
  - The analytics query was:

    ```kql
    suricata_CL
    | where TimeGenerated > ago(14d)
    | extend Event = parse_json(RawData)
    | where tostring(Event.event_type) == "alert"
    | where tostring(Event.alert.signature) == "LAB TEST: HTTP HEAD request to Juice Shop"
    | project
        TimeGenerated,
        SourceIP = tostring(Event.src_ip),
        DestinationIP = tostring(Event.dest_ip),
        Signature = tostring(Event.alert.signature),
        Severity = toint(Event.alert.severity),
        FlowID = tostring(Event.flow_id)
    ```

  - Sentinel alert metadata recorded `Search Query Results Overall Count: 5`, `ProcessedBySentinel: True`, and `Alert generation status: Full alert created`.
- Timeline:
  - 2026-12-08 15:52:17 UTC: First matching Suricata alert, originating from `10.0.2.4`.
  - 2026-12-08 16:51:27 UTC: Second matching alert, also originating from `10.0.2.4`.
  - 2026-12-12 13:47:02 UTC: Third matching alert, originating from `10.0.2.5`.
  - 2026-12-14 09:12:21 UTC: Fourth matching alert, originating from `10.0.2.5`.
  - 2026-12-14 10:02:27 UTC: Fifth matching alert, originating from `10.0.2.5`.
  - 2026-12-17 08:31:06 UTC: Microsoft Sentinel generated the Medium-severity scheduled analytics alert.
- Scope and business impact: The observed traffic involved the private SOC lab environment and the Juice Shop test application. The reviewed HTTP requests returned status 200. No successful exploitation, data disclosure, or compromise was established from the available evidence. No production impact was identified.
- Classification and confidence: Likely benign lab activity; moderate confidence. Three scanner-originated events correspond to the authorised lab testing activity. The two IDS-originated events remain unexplained and should not be treated as definitively authorised without further validation.
- Containment approval/action: No containment action was taken. The activity was observed within the isolated lab environment, and the available evidence did not establish a compromise requiring containment.
- Validation and rollback: Reviewed the Sentinel alert metadata, confirmed five matching Suricata alert records, and correlated their flow IDs with HTTP events. The requests were identified as HEAD requests to the Juice Shop root path returning HTTP 200. No rollback was required.
- Closure reason: The detection and alert-generation workflow was successfully validated. The available evidence indicates likely benign lab activity, with no confirmed compromise. The unexplained IDS-originated events are documented as an outstanding limitation.
- Lessons learned: Suricata telemetry was successfully ingested into Microsoft Sentinel through the configured data collection pipeline. A scheduled analytics rule was required to convert matching log records into a Sentinel alert and incident. Correlating alert records with HTTP events and flow IDs provided additional investigative context. Future improvements should include clearer attribution of traffic originating from monitoring infrastructure and tighter analytics-rule scheduling to avoid repeatedly matching historical events.
