# Unit 03 - Sysmon and Process Telemetry

## Objective

Install and configure Microsoft Sysmon to collect
endpoint telemetry and investigate process execution,
command-line activity, and parent-child process
relationships.

## Tools Used

- VMware Workstation Pro
- Windows 11 Pro
- Microsoft Sysmon
- Windows Event Viewer
- Windows PowerShell

---

## Investigation 1 - Notepad Process Analysis
![Notepad Process Creation](screenshots/event1-notepad-process.png)
This screenshot was taken on 9/3/26 and shows the creation of a Notepad process. This is supported by Sysmon Event ID 1 and the Image field, which identifies the executable as C:\Program Files\WindowsApps\Microsoft.WindowsNotepad_11.2607.14.0_x64__8wekyb3d8bbwe\Notepad\Notepad.exe. The process was executed by user SOC-WIN11\adpte. The CommandLine field shows "C:\WINDOWS\system32\notepad.exe", indicating the command used to launch Notepad. Sysmon also recorded the SHA-256 hash 03745E9E21684C0E6D9FDC50D91CAA0935F4BAF50F626C11987AB7D6991D58D1 for the executable. Based on the available evidence and the known activity performed during this lab, this process execution appears benign. Additional process information, particularly the ParentImage and ParentCommandLine fields, should be reviewed to determine which process launched Notepad.

---

## Investigation 2 – Encoded PowerShell Execution
![Sysmon Encoded PowerShell Event](screenshots/event1-encoded-powershell.png)

On October 3, 2026, at 10:37:25 AM, Sysmon recorded an Event ID 1 (Process Creation) on the endpoint SOC-WIN11.
The process was executed under the user account SOC-WIN11\adpte and assigned Process ID 8136. The Image field identified the executable as:
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
The CommandLine field contained the -NoProfile and -EncodedCommand arguments, indicating that PowerShell was launched without loading its profile scripts and was instructed to execute a Base64-encoded command.
The ParentImage and ParentCommandLine fields identified another PowerShell process as the parent process, with a Parent Process ID of 1284.
The following identifiers were recorded:
SHA-256 Hash:
7600FFE12DA441FE89D035B13801E8E91D064BC544A27B19A5CF49F6AB8B18F5
Parent Process GUID:
{79e52497-3cc2-6ac1-090e-000000000900}
Security Analysis
The use of the -EncodedCommand argument represents potentially suspicious behavior because encoded commands can obscure the underlying instructions being executed.
However, encoded PowerShell commands are not inherently malicious and may be used for legitimate administrative purposes.
The recorded SHA-256 hash matches the hash identified during the previous PowerShell investigation. This demonstrates that the same executable can be associated with different behaviors depending on its command-line arguments.
Based on the known activity performed during this controlled lab, the process creation is consistent with an intentional, benign simulation.<br>

Controlled Powershell Command 

![PowerShell Encoded Command Execution](screenshots/powershell-encoded-command-execution.png) <br>

Safely Decoding Powershell Command 

![Decoded PowerShell Command](screenshots/powershell-decoded-command.png)
---

## Skills Developed

- Endpoint security monitoring
- Sysmon Event ID 1 analysis
- Process creation investigation
- Executable path identification
- Command-line analysis
- SHA256 file hash interpretation
- Parent-child process analysis
- Evidence-based security reporting

