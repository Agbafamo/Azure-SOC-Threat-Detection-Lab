# Incident investigation

1. Open an incident in Sentinel and review severity, title, entities and alerts.
2. Verify time range, source/destination, signature and raw EVE records. Reconstruct a UTC timeline using flow IDs and correlate application logs if available.
3. Compare with authorised test activity, baseline traffic and approved threat intelligence. Avoid sending private addresses or sensitive data to public enrichment services.
4. Determine whether the event is true positive, false positive or benign positive. Document confidence and whether exploitation was actually established.
5. Recommend proportionate containment only when justified; preserve evidence. Obtain approval for changes, validate impact and record rollback.
6. Close the incident with classification, reasoning and lessons learned.

## References

- [Incident report template](incident-report-template.md)
- [Completed incident investigation](investigation-reports/incident-001-suricata-alert-investigation.md)
- [Incident triage](incident-triage.md)
