# Investigating Windows

## Objective

Investigate a compromised Windows machine. Find the Windows version, the last user who logged in, persistence mechanisms, malicious accounts and tasks, and other signs of compromise.

## Tools Used

- Command Prompt and PowerShell (`systeminfo`, `net user`, `net localgroup`, `Get-WinEvent`, `Get-FileHash`)
- Event Viewer
- Registry Editor
- Local Users and Groups
- Task Scheduler
- Windows Firewall (Inbound Rules)
- VirusTotal (hash lookup)

## What I Did

### 1. Checked the Windows version

I ran `systeminfo` and checked the OS name to find the version and year of the Windows machine.

### 2. Found which user logged in last

I used `Get-WinEvent` and Event Viewer to check logons.

![Event Viewer desktop app](../assets/Pasted%20image%2020260802211706.png)

*Figure: Event Viewer, used to check logon events.*

The key login event IDs are:

- **4624:** An account was successfully logged on.
- **4625:** A failed logon attempt occurred (bad password).

![Key login event IDs 4624 and 4625](../assets/Pasted%20image%2020260802212031.png)

*Figure: Key login event IDs: 4624 for a successful logon and 4625 for a failed logon attempt.*

I filtered the Security log for Event ID **4624**.

![Filter Current Log set to Security log and Event ID 4624](../assets/Pasted%20image%2020260802212017.png)

*Figure: Filtering the Security log for Event ID 4624 (successful logons).*

The filtered results show a list of Audit Success events with their dates and times.

![Filtered Audit Success events for Event ID 4624](../assets/Pasted%20image%2020260802212326.png)

*Figure: Audit Success events returned by the Event ID 4624 filter.*

### 3. Checked user accounts with `net user`

`net user` is a built-in Windows Command Prompt command. It is used to view, create, modify, and manage local user accounts on a Windows computer.

I ran `net user john` to check the account named John.

![net user john command](../assets/Pasted%20image%2020260802213040.png)

*Figure: Running `net user john` to view details of the John account.*

The output shows account details such as full name, account active status, password dates, last logon, and local and global group memberships.

![net user output showing account details](../assets/Pasted%20image%2020260802213105.png)

*Figure: Account details from `net user`, including last logon and group memberships.*

### 4. Found the IP the system connects to at startup

Next, I checked what IP the system connects to when it first starts. This is the remote machine the malware is trying to contact. On boot, the machine connects to the attacker's remote system.

I opened the Registry Editor through System Configuration and went to the `Run` key:

```text
HKEY_LOCAL_MACHINE
 └─ SOFTWARE
     └─ Microsoft
         └─ Windows
             └─ CurrentVersion
                 └─ Run
```

The `Run` key is a special Windows Registry key. Windows checks this key every time a user logs in. Any program listed there is automatically started. Attackers use the Run key for persistence:

```text
Windows starts
      |
      v
Checks the Run key
      |
      v
Finds UpdateSvc
      |
      v
Runs nc.exe
      |
      v
Connects to 10.34.2.3
```

In the screenshot, the Run key contains a `BadrClient` value pointing to `wscript.exe "C:\badr\start-ba...` and an `UpdateSvc` value pointing to `C:\TMP\p.exe`.

![Registry Run key showing BadrClient and UpdateSvc values](../assets/Pasted%20image%2020260802215119.png)

*Figure: The Run key contains `BadrClient` and `UpdateSvc` values that start programs at logon.*

### 5. Checked which accounts had administrative privileges

I opened Local Users and Groups and checked the **Administrators** group. Its members were **Administrator**, **Guest**, **Jenny**, and **ssm-user**.

![Administrators group members in Local Users and Groups](../assets/Pasted%20image%2020260802220450.png)

*Figure: The Administrators group contains Administrator, Guest, Jenny, and ssm-user.*

I confirmed this from the command line with `net localgroup Administrators`. Administrators have complete and unrestricted access to the computer/domain.

![net localgroup Administrators output](../assets/Pasted%20image%2020260802220754.png)

*Figure: `net localgroup Administrators` lists Administrator, Guest, Jenny, and ssm-user.*

### 6. Found the malicious scheduled task

I opened Task Scheduler to find the name of the malicious scheduled task. A **TMP folder** is used to store temporary files that programs or Windows create while they are running. The common path is:

```text
C:\Users\<username>\AppData\Local\Temp
```

The Task Scheduler Library listed tasks such as `BadrClient`, `Clean file system`, `falshupdate22`, and `update windows`. The selected task's action was "Start a program" with the details `C:\TMP\nc.ps1 -l 1348`.

![Task Scheduler Library with a task starting C:\TMP\nc.ps1](../assets/Pasted%20image%2020260802221650.png)

*Figure: A scheduled task whose action starts `C:\TMP\nc.ps1 -l 1348`.*

### 7. Checked when special privileges were first assigned

During the compromise, I checked at what time Windows first assigned special privileges to a new logon. This is Event ID **4672** (special privileges assigned). I filtered the Security log for Event ID 4672, from 3/2/2019 onwards.

![Filter Current Log set to Event ID 4672](../assets/Pasted%20image%2020260802233046.png)

*Figure: Filtering the Security log for Event ID 4672 (special privileges assigned to a new logon).*

### 8. Hashed a suspicious file

In `C:\TMP`, I found files including `sys.txt`, `WMIBackdoor.ps1`, and `xCmd.exe`. I hashed `mim.exe` with `Get-FileHash`. Its SHA256 hash was:

```text
F8F1C210A8C863EFC0F6B8AC3553030A14A702CE8CF573CB5E9CD58F70C7C622
```

![Get-FileHash output for mim.exe in C:\TMP](../assets/Pasted%20image%2020260802234124.png)

*Figure: `Get-FileHash ./mim.exe` shows the SHA256 hash of the suspicious file in `C:\TMP`.*

Common file extensions found during the investigation:

| File Extension | Meaning | Runs With |
|---|---|---|
| `.exe` | Executable program | Windows |
| `.bat` | Batch script | Command Prompt (cmd) |
| `.ps1` | PowerShell script | PowerShell |
| `.py` | Python script | Python |

I looked the hash up on VirusTotal. **49 of 69** security vendors flagged the file as malicious. The popular threat label was `trojan.mimikatz/msilheracles`, with family labels mimikatz, msilheracles, and powershell.

![VirusTotal result flagging the file as malicious](../assets/Pasted%20image%2020260802234809.png)

*Figure: VirusTotal shows 49/69 vendors flagging the file, labelled trojan.mimikatz/msilheracles.*

### 9. Checked the hosts file

The Windows **hosts file** lets you manually map hostnames to IP addresses before DNS is queried. The hosts file on this machine contained entries such as:

- `127.0.0.1` for `www.virustotal.com`, `www.www.com`, and `dci.sophosupd.com`
- `10.2.2.2` for `update.microsoft.com`
- `76.32.97.132` for `google.com` and `www.google.com`

![Hosts file entries mapping domains to IP addresses](../assets/Pasted%20image%2020260803000138.png)

*Figure: The hosts file maps google.com to 76.32.97.132 and blocks security sites with 127.0.0.1.*

This is **hosts file poisoning**, also called **hosts file hijacking**:

```text
You type google.com
        |
        v
Check Hosts File
        |
        v
Found: google.com -> 76.32.97.132
        |
        v
Connect to 76.32.97.132
```

A WHOIS lookup on `76.32.97.132` showed the IP is part of a block owned by **Charter Communications**, not Google.

![WHOIS result for 76.32.97.132 showing Charter Communications](../assets/Pasted%20image%2020260803000532.png)

*Figure: A WHOIS lookup shows 76.32.97.132 belongs to Charter Communications, not Google.*

### 10. Checked firewall inbound rules

I checked which ports were open in the firewall inbound rules. The rules allowed TCP ports **1337**, **8888**, **9955**, and **80**, plus a UDP rule, all from any remote address.

![Firewall inbound rules allowing TCP ports 1337, 8888, 9955, and 80](../assets/Pasted%20image%2020260803001342.png)

*Figure: Inbound rules allow TCP 1337, 8888, 9955, and 80 from any remote address.*

### 11. Noted the IIS default website root

**IIS (Internet Information Services)** is a flexible, secure, and manageable web server software created by Microsoft. It runs on Windows to host websites, services, and ASP.NET applications. The default file location for the IIS default website root directory is `C:\inetpub\wwwroot`.

![IIS default website root directory C:\inetpub\wwwroot](../assets/Pasted%20image%2020260803001634.png)

*Figure: The IIS default website root directory is `C:\inetpub\wwwroot`.*

## Findings

- The malware used the registry `Run` key (`UpdateSvc`) to start at logon and connect to `10.34.2.3`.
- The Administrators group contained Administrator, Guest, Jenny, and ssm-user.
- A scheduled task started `C:\TMP\nc.ps1 -l 1348`.
- Event ID 4672 marks when special privileges were assigned to a new logon.
- `C:\TMP\mim.exe` was flagged by 49/69 VirusTotal vendors as trojan.mimikatz/msilheracles.
- The hosts file was poisoned: google.com pointed to `76.32.97.132` (Charter Communications), and security sites were blocked with `127.0.0.1`.
- Firewall inbound rules opened TCP ports 1337, 8888, 9955, and 80 to any remote address.

## What I Learned

- Event IDs 4624, 4625, and 4672 help track logons and privilege assignment.
- The registry `Run` key and scheduled tasks are common persistence locations.
- `net user` and `net localgroup` quickly show account and group details.
- Hashing a file with `Get-FileHash` and checking it on VirusTotal confirms whether it is malicious.
- Hosts file poisoning can redirect trusted domains to attacker-controlled IPs before DNS is queried.

## Conclusion

The machine showed clear signs of compromise: Run key persistence, a malicious scheduled task, a Mimikatz-related file in `C:\TMP`, a poisoned hosts file, and open firewall ports. Checking logs, accounts, persistence locations, and network settings together gave a full picture of the attack.
