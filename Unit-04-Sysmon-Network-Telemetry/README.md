### [Unit 04 - Sysmon and Network Telemetry](./Unit-04-Sysmon-Network-Telemetry/)

Investigation of network connections, source and
destination IP addresses, ports, protocols, and
process-to-network event correlation.

### Sysmon Configuration Before Network Monitoring

![Default Sysmon Configuration](screenshots/sysmon-default-configuration.png)

### Sysmon Configuration After Network Monitoring

![Updated Sysmon Configuration](screenshots/sysmon-network-configuration.png)

### Investigation Status

Network monitoring was enabled in Sysmon, and successful outbound TCP connectivity was verified using PowerShell. However, Sysmon Event ID 3 was not generated during testing.

Troubleshooting included service and driver verification, configuration change analysis, direct event log queries, alternative network connectivity tests, and an XML-based configuration attempt.

The root cause remains under investigation. Further telemetry validation is required before network monitoring can be considered fully operational.

**Status:** Partially Complete — Troubleshooting Pending
