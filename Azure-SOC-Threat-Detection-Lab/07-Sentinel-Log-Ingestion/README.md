# Microsoft Sentinel log ingestion

## Portal implementation
1. Create a Log Analytics workspace and onboard it to Microsoft Sentinel.
2. Install Azure Monitor Agent on the sensor with a supported managed identity. Confirm extension provisioning and connectivity.
3. Create a custom table `suricata_CL` with `TimeGenerated` (datetime) and `Event` (dynamic). This is the schema used by all supplied queries.
4. Create a custom JSON log DCR targeting `/var/log/suricata/eve.json` on Linux. Define source fields based on a real redacted EVE sample; use the transformation example as a starting point. Ensure the stream output matches the table schema. Use a DCE if required by the network configuration.
5. Associate the DCR to the sensor VM; check file accessibility and AMA health. Generate known lab traffic and check the workspace.

## Transformation
The example assumes source columns `timestamp`, `event_type`, `src_ip`, `dest_ip`, `src_port`, `dest_port`, `proto`, `alert`, `http`, `flow`, `flow_id`. Configure matching stream declarations or adapt the transformation to the actual schema. Custom JSON ingestion capabilities and portal fields may vary. If you already have flat columns, adapt the queries rather than creating a conflicting table.

## Validation
Run `log-validation.kql`. Compare event times and source/destination values with EVE records. Confirm the agent can read newly appended records and that log rotation does not break collection. Use Analytics table plan for scheduled analytics compatibility.

Reference: [Custom JSON logs](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/data-collection-log-json).
