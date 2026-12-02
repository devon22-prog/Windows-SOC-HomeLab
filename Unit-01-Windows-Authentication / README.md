# Unit 01 - Windows Authentication

## Objective

Investigate Windows authentication events using
Windows Event Viewer to distinguish between
interactive logons, service logons, and legitimate
operating system activity.

## Tools Used

- VMware Workstation Pro
- Windows 11 Pro
- Windows Event Viewer
- XML Event Filtering
## Investigation 1 - Service Logon


![Service Logon](https://raw.githubusercontent.com/devon22-prog/Windows-SOC-HomeLab/refs/heads/main/Unit-01-Windows-Authentication%20/%20%20screenshots/Unit%2001%20investigation%20evidence.png)

This picture was found in the event viewer and it shows after searching for event ID 4624 because that shows a successful login
A successful service logon( Event ID 4624, Logon Type 5) occurred on SOC-WIN11. The authentication was associated with the computer identity SOC-WIN11$ in the WORKGROUP environment and originated from C:\Windows\System32\services.exe. The activity is consistent with normal windows service activity and, based on the available evidence does not appear suspicious

---

## Investigation 2 - Interactive Logon

![Interactive Logon - Desktop Window Manager](https://raw.githubusercontent.com/devon22-prog/Windows-SOC-HomeLab/refs/heads/main/Unit-01-Windows-Authentication%20/%20%20screenshots/4624-interactive-logon-dwm.png)

In this image I used the XML code on the left to do a specified search for logon type 2 which is an interactive logon meaning someone logged on locally. A report of this logon would look like
A successful logon (EVENT ID 4624 Logon Type 2) occurred on SOC WIN11. The new logon was associated with the user DWM-1 in the Windows Manager domain and originated from C:\Windows\System32\winlogon.exe. The account and process are associated with windows desktop/session management. Based on the available evidence, the activity appears consistent with normal Windows operation system activity and does not appear suspicious

---

## Investigation 3 - Microsoft Account Logon

![Microsoft Account Logon](https://raw.githubusercontent.com/devon22-prog/Windows-SOC-HomeLab/refs/heads/main/Unit-01-Windows-Authentication%20/%20%20screenshots/Unit%2001%20logon%20evidence.png)

This image is the same idea but this time It is of an actual user logon
A saucerful logon(Event ID 4624, Logon Type 2) occurred on 8/19/2026 4:56:15 PM The authentication was associated with with my Microsoft account in the Microsoft Account domain. The authenitcation pacakge was CloudAP, and the associated process was C:\Windows\System32\oobe\UserOOBEBroker.exe. The event occurred during the initial windows 11 setup process. Based on the account, auth method, process, timestamp, and known activity this logon appears legitamate and does not indicate suspicious activity

## Skills Developed

- Windows Security Event Log analysis
- Authentication event investigation
- Event ID and logon type interpretation
- XML-based event filtering
- Benign activity identification
- Evidence-based security reporting
