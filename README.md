# Windows-SOC-HomeLab
# Windows SOC Home Lab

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

### Lab 1: Windows Authentication Analysis
Investigated Windows Security Event ID 4624 and compared interactive and service logons using account identities, logon types, and process information.

### Lab 2: Account Activity and Failed Logons
Created a local test account and investigated Event IDs 4720, 4625, and 4624. Correlated multiple failed authentication attempts followed by a successful logon and assessed the activity using available evidence.

### Lab 3: Sysmon Process Creation Analysis
Installed Microsoft Sysmon and investigated Event ID 1. Examined process execution details, command lines, executable paths, hashes, and parent-child process relationships involving PowerShell and Notepad.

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
