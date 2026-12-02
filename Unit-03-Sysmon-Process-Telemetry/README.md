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

## Skills Developed

- Endpoint security monitoring
- Sysmon Event ID 1 analysis
- Process creation investigation
- Executable path identification
- Command-line analysis
- SHA256 file hash interpretation
- Parent-child process analysis
- Evidence-based security reporting

