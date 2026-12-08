# Windows-SOC-HomeLab

## Project Overview

This project documents my hands-on cybersecurity training using a Windows 11 virtual machine and Windows security monitoring tools.

The objective is to develop practical Security Operations Center (SOC) analyst skills by generating controlled system activity, collecting security telemetry, investigating events, and documenting findings.

## Lab Environment

- VMware Workstation Pro
- Windows 11 Pro virtual machine (`SOC-WIN11`)
- Windows Event Viewer
- Microsoft Sysmon
- PowerShell

## Investigations

###  [Unit 01 - Windows Authentication Analysis](./Unit-01-Windows-Authentication%20/)
Investigated Windows Security Event ID 4624 and compared interactive and service logons using account identities, logon types, and process information.

### [Unit 02 - Account Activity and Failed Logon Analysis](./Unit-02-Account-Activity/)
Created a local test account and investigated Event IDs 4720, 4625, and 4624. Correlated multiple failed authentication attempts followed by a successful logon and assessed the activity using available evidence.

### [Unit 03 - Sysmon and Process Telemetry](./Unit-03-Sysmon-Process-Telemetry/)
Installed Microsoft Sysmon and investigated Event ID 1. Examined process execution details, command lines, executable paths, hashes, and parent-child process relationships involving PowerShell and Notepad.

### [Unit 04 - Sysmon and Network Telemetry](./Unit-04-Sysmon-Network-Telemetry/)
Status: In Progress

### [Unit 05 - SIEM and KQL Fundamentals](./Unit-05-SIEM-and-KQL/)

- SIEM architecture and log analysis
- Kusto Query Language (KQL)
- Security event filtering and aggregation
- Security event correlation
- Detection query development

**Status:** In Progress
## Skills Practiced

- Windows security event analysis
- Authentication log investigation
- Event correlation
- Endpoint process monitoring
- Sysmon telemetry analysis
- Parent-child process analysis
- Evidence-based security reporting

## Project Status

In progress. Future exercises will focus on PowerShell telemetry, detection logic, and additional endpoint security investigations.

## Disclaimer

All activities were performed in an authorized personal lab environment for educational purposes.
