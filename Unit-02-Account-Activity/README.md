# Unit 02 - Account Activity and Failed Logon Analysis

## Objective

Investigate Windows account creation, failed authentication
attempts, and successful logons to identify potentially
suspicious account activity.

## Tools Used

- VMware Workstation Pro
- Windows 11 Pro
- Windows Event Viewer

## Investigation 1 - Local Account Creation
![Local Account Creation](screenshots/4720-account-creation.png)
Creation of a new user 

---

## Investigation 2 - Failed Logon Analysis
![Failed Logon Evidence](screenshots/4625-failed-logon.png)
A new local user account named labuser was created on SOC-WIN11 on August 23, 2026 at 1238 PM. Event ID 4720 identifies adpte as the account responsible for creating the new account. The User Account Control attributes indicate that labuser was created as an enabled normal account.

---

## Investigation 3 - Authentication Event Correlation
![Authentication Event Correlation](screenshots/4625-4624-event-correlation.png)
On August 23rd  20226 at 12:25 PM Event ID 4625 identifies that labuser had failed a logon attempt. The logon type was 2 indicating that it was an interactive logon due to an unknown username or bad password. The status of the failure is 0xC000006D meaning there was a logon failure and the sub status is 0xC000006A meaning that an incorrect password for an existing account was entered. The source IP address was 127.0.0.1. Based on the evidence of a failed logon attempt due to an incorrect password followed immediately by a successful logon I would classify this as no severity.

---

## Skills Developed

- Account activity monitoring
- Windows Security Event Log analysis
- Authentication failure analysis
- Status and SubStatus code interpretation
- Event correlation
- Security severity assessment
- Evidence-based incident reporting
