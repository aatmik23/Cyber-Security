# Investigating Windows

**Author:** Aatmik Mishra, B.Tech CSE student
**Platform:** TryHackMe

| Item | Detail |
|---|---|
| Lab | TryHackMe — Investigating Windows |
| Tools | Command Prompt and PowerShell, Event Viewer, Registry Editor, Local Users and Groups, Task Scheduler, Windows Firewall, VirusTotal |
| Skills demonstrated | Windows event-log analysis, persistence hunting (Run key, scheduled tasks), account review, file hashing and threat-intelligence lookup, hosts-file and firewall review |
| Verdict | Compromised — registry and scheduled-task persistence, extra admins, Mimikatz tool, poisoned hosts file, open port 1337 |

## Objective

The goal of this lab was to investigate a compromised Windows machine. I had to answer questions about the system, such as the Windows version, the last user who logged in, how the malware kept persistence, which accounts had admin rights, and what changes the attacker made to the system.

## Tools Used

- Command Prompt and PowerShell — `systeminfo`, `net user`, `net localgroup`, `Get-WinEvent`, `Get-FileHash`
- Event Viewer — checking Security log events
- Registry Editor — checking the Run key for persistence
- Local Users and Groups — checking administrator accounts
- Task Scheduler — checking scheduled tasks
- Windows Firewall — checking inbound rules
- VirusTotal — checking the hash of a suspicious file

## What I Did

### 1. Checked the Windows version

The first question was the version and year of the Windows machine. I used the `systeminfo` command and checked the OS name in its output.

### 2. Found the last logged-in user

To find which user logged in last, I used the Windows event logs. In PowerShell, `Get-WinEvent` can read event logs. I also opened the Event Viewer desktop app to check the logs in the GUI.

![](../cyber-security-101/assets/Pasted%20image%2020260802211706.png)
*Figure: Opening the Event Viewer desktop app.*

The key login Event IDs are:

- **4624** — an account was successfully logged on.
- **4625** — a failed logon attempt occurred (bad password).

![](../cyber-security-101/assets/Pasted%20image%2020260802212031.png)
*Figure: Key login Event IDs 4624 and 4625.*

I filtered the Security log for Event ID 4624 to see successful logons.

![](../cyber-security-101/assets/Pasted%20image%2020260802212017.png)
*Figure: Filtering the Security log for Event ID 4624.*

The filtered list showed many Audit Success events with their dates and times. The most recent successful logon events are at the top of the list.

![](../cyber-security-101/assets/Pasted%20image%2020260802212326.png)
*Figure: Filtered 4624 events showing successful logons by date and time.*

### 3. Checked user accounts with `net user`

`net user` is a built-in Windows Command Prompt command used to view, create, modify and manage local user accounts on a Windows computer. I checked the account named John:

```text
net user john
```

![](../cyber-security-101/assets/Pasted%20image%2020260802213040.png)
*Figure: Running `net user john` to check the John account.*

The output showed account details such as whether the account is active, when the password was last set, the last logon time, and the local and global group memberships.

![](../cyber-security-101/assets/Pasted%20image%2020260802213105.png)
*Figure: Account details for the user, including last logon and group memberships.*

### 4. Checked what the system connects to at startup

The next question was: what IP does the system connect to when it first starts? This is the remote machine the malware is trying to contact. On boot, the machine connects back to the attacker.

I checked this in the Registry Editor, under the Run key:

```text
HKEY_LOCAL_MACHINE
 └─ SOFTWARE
     └─ Microsoft
         └─ Windows
             └─ CurrentVersion
                 └─ Run
```

The Run key is a special Windows Registry key. Windows checks this key every time a user logs in, and any program listed there is automatically started. Attackers use the Run key for persistence, so their malware runs again after every restart or logon.

In the Run key I found an entry named `UpdateSvc`. Its value pointed to a program in the `C:\TMP` folder. The flow works like this:

```text
Windows starts
      ↓
Checks the Run key
      ↓
Finds UpdateSvc
      ↓
Runs the program (nc.exe)
      ↓
Connects to 10.34.2.3
```

So when the system first starts, it connects to **10.34.2.3**, the attacker's remote machine. The name `UpdateSvc` looks like a normal Windows update service, which helps it hide.

![](../cyber-security-101/assets/Pasted%20image%2020260802215119.png)
*Figure: The Run key showing the UpdateSvc entry pointing to C:\TMP.*

### 5. Checked which accounts had administrative privileges

I opened Local Users and Groups and checked the Administrators group. The members were:

- Administrator
- Guest
- Jenny
- ssm-user

![](../cyber-security-101/assets/Pasted%20image%2020260802220450.png)
*Figure: Members of the Administrators group in Local Users and Groups.*

I confirmed the same list from PowerShell:

```text
net localgroup Administrators
```

The output showed the same four members: Administrator, Guest, Jenny and ssm-user. Accounts like Guest and Jenny having full admin rights is suspicious, because administrators have complete and unrestricted access to the computer.

![](../cyber-security-101/assets/Pasted%20image%2020260802220754.png)
*Figure: `net localgroup Administrators` confirming the admin accounts.*

### 6. Checked the scheduled tasks

Next I checked Task Scheduler for a malicious scheduled task. A TMP (Temp) folder is used to store temporary files that programs or Windows create while they are running. The common Temp path is:

```text
C:\Users\<username>\AppData\Local\Temp
```

A scheduled task that runs a program from a Temp folder is a red flag, because normal software usually runs from Program Files or System32.

In the Task Scheduler Library I saw tasks such as BadrClient, "check logge...", "Clean file sy...", falshupdate22, "npcapwatch..." and "update wind...". One task action was set to start a program from the Temp folder:

```text
Start a program    C:\TMP\nc.ps1 -l 1348
```

This is another persistence method. The task runs a PowerShell script, `nc.ps1`, from `C:\TMP`.

![](../cyber-security-101/assets/Pasted%20image%2020260802221650.png)
*Figure: Task Scheduler showing a task that starts C:\TMP\nc.ps1.*

### 7. Checked when special privileges were first assigned

During the compromise, Windows assigned special privileges to a new logon. This is recorded as Event ID **4672** — special privileges assigned to new logon.

I filtered the Security log for Event ID 4672. The earliest matching event gives the time when Windows first assigned special privileges during the compromise.

![](../cyber-security-101/assets/Pasted%20image%2020260802233046.png)
*Figure: Filtering the Security log for Event ID 4672.*

### 8. Checked the suspicious files in C:\TMP

I listed the files in `C:\TMP`. It contained files such as `sys.txt`, `WMIBackdoor.ps1` and `xCmd.exe`, dated 3/2/2019. The name `WMIBackdoor.ps1` itself looks malicious.

I calculated the SHA256 hash of `mim.exe` in that folder:

```powershell
Get-FileHash ./mim.exe
```

The SHA256 hash was:

```text
F8F1C210A8C863EFC0F6B8AC3553030A14A702CE8CF573CB5E9CD58F70C7C622
```

![](../cyber-security-101/assets/Pasted%20image%2020260802234124.png)
*Figure: Get-FileHash showing the SHA256 hash of C:\TMP\mim.exe.*

For reference, the common file extensions I noted in this lab are:

| File Extension | Meaning | Runs With |
|---|---|---|
| `.exe` | Executable program | Windows |
| `.bat` | Batch script | Command Prompt (cmd) |
| `.ps1` | PowerShell script | PowerShell |
| `.py` | Python script | Python |

### 9. Checked the file hash on VirusTotal

I searched the hash on VirusTotal. The result was clear: **49 out of 69 security vendors flagged this file as malicious**. The popular threat label was `trojan.mimikatz/msilheracles`, with threat categories trojan, hacktool and pua, and family labels mimikatz, msilheracles and powershell.

So `mim.exe` was actually a Mimikatz-related credential-theft tool, renamed to hide on the system.

![](../cyber-security-101/assets/Pasted%20image%2020260802234809.png)
*Figure: VirusTotal result — 49/69 vendors flagged the file as malicious, labelled trojan.mimikatz.*

### 10. Checked the hosts file

The Windows hosts file lets you manually map hostnames to IP addresses before DNS is queried. I checked its contents and found many fake entries, for example:

```text
127.0.0.1    www.virustotal.com
127.0.0.1    dci.sophosupd.com
10.2.2.2     update.microsoft.com
76.32.97.132 google.com
76.32.97.132 www.google.com
```

![](../cyber-security-101/assets/Pasted%20image%2020260803000138.png)
*Figure: Hosts file entries pointing security and update sites to wrong IPs.*

This is called **hosts file poisoning** or **hosts file hijacking**. It works like this:

```text
You type google.com
        │
        ▼
Check Hosts File
        │
        ▼
Found: google.com → 76.32.97.132
        │
        ▼
Connect to 76.32.97.132
```

The entries pointing VirusTotal and Sophos update domains to 127.0.0.1 block the user from checking files or updating antivirus. The Microsoft update entry pointing to 10.2.2.2 is also fake. And google.com was redirected to 76.32.97.132.

A WHOIS lookup on 76.32.97.132 showed that the IP is part of a block owned by Charter Communications, not Google. That confirms the google.com entry was planted by the attacker.

![](../cyber-security-101/assets/Pasted%20image%2020260803000532.png)
*Figure: WHOIS result showing 76.32.97.132 belongs to Charter Communications, not Google.*

### 11. Checked the firewall inbound rules

I checked the Windows Firewall inbound rules to see which ports were open. The highlighted rule allowed inbound TCP traffic on local port **1337** from any remote address. Other visible rules allowed TCP ports 8888, 9955 and 80, and one UDP rule.

Port 1337 open inbound is suspicious. It is a common attacker port, and it matches the backdoor activity seen on this machine.

![](../cyber-security-101/assets/Pasted%20image%2020260803001342.png)
*Figure: Firewall inbound rules, with TCP port 1337 allowed from any address.*

### 12. Checked the IIS web server

IIS (Internet Information Services) is a web server software created by Microsoft that runs on the Windows operating system to host websites, services and ASP.NET applications.

The default file location for the IIS default website root directory is:

```text
C:\inetpub\wwwroot
```

This is the folder to check when investigating what a web server on a Windows machine is hosting.

![](../cyber-security-101/assets/Pasted%20image%2020260803001634.png)
*Figure: Default IIS website root directory, C:\inetpub\wwwroot.*

## Findings

**Verdict: compromised.** The attacker had two persistence methods, extra admin accounts, a credential-theft tool, and network changes that blocked security tools.

### Persistence

- Run key (`HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run`): entry `UpdateSvc` ran a program from `C:\TMP` at logon and connected out to **10.34.2.3**. The name imitates a Windows update service.
- Scheduled task: action `Start a program    C:\TMP\nc.ps1 -l 1348`. A task running a PowerShell script from `C:\TMP` is a second persistence method. Normal software runs from Program Files or System32, not Temp.

### Accounts and privileges

- Administrators group: Administrator, Guest, Jenny, ssm-user — confirmed in Local Users and Groups and with `net localgroup Administrators`. Guest and Jenny with full admin rights is a sign of compromise.
- Security log: Event ID 4624 (successful logon), 4625 (failed logon), and 4672 (special privileges assigned to new logon). The earliest 4672 event marks when special privileges were first assigned during the compromise.

### Malicious tooling

- `C:\TMP` held `sys.txt`, `WMIBackdoor.ps1`, `xCmd.exe`, and `mim.exe`, dated 3/2/2019.
- `mim.exe` SHA256 (`Get-FileHash`): `F8F1C210A8C863EFC0F6B8AC3553030A14A702CE8CF573CB5E9CD58F70C7C622`.
- VirusTotal: **49/69** vendors flagged it. Label `trojan.mimikatz/msilheracles`; categories trojan, hacktool, pua; family labels mimikatz, msilheracles, powershell. So `mim.exe` was a renamed Mimikatz credential-theft tool.

### Network tampering

- Hosts file poisoning: `127.0.0.1 www.virustotal.com`, `127.0.0.1 dci.sophosupd.com`, `10.2.2.2 update.microsoft.com`, and `76.32.97.132 google.com` / `www.google.com`. This blocks file checks and antivirus updates and redirects Google.
- WHOIS: 76.32.97.132 belongs to Charter Communications, not Google — the entry was planted.
- Firewall: inbound TCP **1337** allowed from any remote address; other visible rules allowed TCP 8888, 9955, and 80, plus one UDP rule. Port 1337 matches the backdoor activity on this machine.
- IIS default website root `C:\inetpub\wwwroot` is the folder to check for hosted web content.

## Skills Demonstrated

- Windows event-log investigation in Event Viewer and PowerShell (`Get-WinEvent`; Event IDs 4624, 4625, 4672).
- Account and group review with `net user` and `net localgroup Administrators`.
- Persistence hunting in the Registry Run key and Task Scheduler.
- Safe malware identification: `Get-FileHash` SHA256 hashing plus VirusTotal lookup, without running the file.
- Hosts-file and firewall-rule review, with WHOIS verification of a suspicious IP.

## What I Learned

- Windows event logs are very useful in an investigation. Event ID 4624 shows successful logons, 4625 shows failed logons, and 4672 shows when special privileges were assigned.
- The Run registry key and scheduled tasks are common persistence methods. Anything running from a Temp folder at startup should be checked.
- Simple commands like `systeminfo`, `net user` and `net localgroup Administrators` answer many investigation questions quickly.
- Hashing a suspicious file with `Get-FileHash` and checking it on VirusTotal is a safe way to identify malware without running it.
- Hosts file poisoning can silently redirect users and block security tools, so the hosts file should always be checked on a compromised machine.
- Firewall rules and extra admin accounts are easy places for an attacker to keep access, and they must be reviewed during cleanup.

## Conclusion

This machine was clearly compromised. The attacker had persistence through the Run key and a scheduled task, extra administrator accounts, a Mimikatz tool in `C:\TMP`, a poisoned hosts file, and an open inbound port 1337. By checking the event logs, registry, user groups, scheduled tasks, file hashes, hosts file and firewall rules step by step, I could build a clear picture of what the attacker changed on the system. This lab taught me the basic Windows investigation process that a SOC analyst follows.
