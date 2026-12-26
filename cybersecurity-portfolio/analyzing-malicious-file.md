# Analyzing a Malicious File

**Author:** Aatmik Mishra
**Lab:** TryHackMe — malicious file analysis

| Item | Detail |
|---|---|
| Lab | TryHackMe — malicious file analysis |
| Tools | PE file analysis tool, VirusTotal, FLOSS, Process Explorer, Process Monitor, packet capture view |
| Skills demonstrated | Static PE analysis (hashes, entropy, imports, manifest), string extraction, threat-intelligence lookup, live process and network monitoring, indicator defanging |
| Verdict | Malicious — fake Regedit; `trojan.msil/barys`, 58/72 VirusTotal detections |

## Objective

To analyze a suspicious Windows executable found in `C:\Users\Administrator\Desktop\Sample`, check whether it was really the Windows Registry Editor it claimed to be, and collect indicators such as hashes, imported functions, strings, process behaviour, and network connections.

## Tools Used

- PE file analysis tool (file properties, headers, functions, strings, manifest, and version information)
- VirusTotal
- FLOSS
- Process Explorer
- Process Monitor
- Packet capture view (TCP connections)

## What I Did

### 1. Checked the file properties

The sample was `windows.exe` in the `C:\Users\Administrator\Desktop\Sample` folder.

The PE analysis tool showed:

- File size: 2,004,480 bytes
- File type: executable, 64-bit, GUI subsystem
- Description: `REGEDIT`
- File version: `6.3.9600.16384 (winblue_rtm)`
- Signature: Microsoft .NET
- .NET version: `v4.0.30319`
- Indicators: 28
- Functions: 102
- Strings: 23,914
- Sections: 99.97%
- Entropy: 7.999
- Rich header: n/a
- Certificate: n/a
- Manifest: administrator

Hashes shown in the tool:

- MD5: `9FDD4767DE5AEC8E577C1916ECC3E1D6`
- SHA1: `A1BC55A7931BFCD24651357829C460FD3DC4828F`
- SHA256: `e9627ebaac562067759681dceba8dde8d83b1d813af8181948c549e342f67c0e`

![](../cyber-security-101/assets/Pasted%20image%2020260813174947.png)
*Figure: PE file properties for the sample in the Desktop Sample folder, showing hashes, entropy 7.999, description REGEDIT, and a missing rich header.*

### 2. Checked the hash on VirusTotal

58 out of 72 security vendors flagged the file as malicious.

VirusTotal showed:

- File name: `etc-50-100=new.exe`
- Size: 1.91 MB
- Popular threat label: `trojan.msil/barys`
- Threat categories: trojan, dropper, miner
- Family labels: msil, barys, cryp
- Tags included: `spreader`, `calls-wmi`, `checks-disk-space`, `detect-debug-environment`, `long-sleeps`, `obfuscated`, `executes-dropped-file`, `cve-2014-3931`, and `exploit`

![](../cyber-security-101/assets/Pasted%20image%2020260813174901.png)
*Figure: VirusTotal result — 58/72 vendors flagged the file, with threat label trojan.msil/barys.*

### 3. Checked whether it was really Regedit

The Windows Registry is a large database of Windows settings. Regedit is the program used to view and change that database.

The real Regedit tool is normally in `C:\Windows\System32`. This file was in a user's Desktop Sample folder. That location did not match a normal Regedit file.

The version information also looked wrong:

- Comments: `Редактор реестра` ("Registry Editor")
- CompanyName: `Операционная система Microsoft® Windows®` ("Microsoft® Windows® Operating System")
- FileDescription: `REGEDIT`
- InternalName: `etc-50-100=new.exe`
- OriginalFilename: `etc-50-100=new.exe`

Russian text in the metadata is suspicious if the user or organisation does not work in a Russian-speaking environment.

The rich header was also missing. The rich header contains information about the tools and compiler used to build a Windows PE file. A missing rich header can be a clue that a file was packed, modified, or obfuscated. Packing hides the original code and makes static analysis harder. A missing rich header alone is not proof of malware, so I checked other indicators as well.

![](../cyber-security-101/assets/Pasted%20image%2020260813180301.png)
*Figure: Missing rich header and Russian version metadata, with internal name etc-50-100=new.exe.*

### 4. Checked the imported functions (IAT)

The functions tab lists the API calls imported by the file. This list is also known as the IAT (Import Address Table). This file had 102 functions.

One function was `set_UseShellExecute`. It lets a process use the operating system shell to execute other processes. Malware often uses this to spawn additional processes.

Other functions in the list included `FromBase64String`, `GetString`, `set_Arguments`, `set_WindowStyle`, `set_CreateNoWindow`, `set_RedirectStandardOutput`, `Start`, `Sleep`, and `GetTempPath`.

![](../cyber-security-101/assets/Pasted%20image%2020260813180549.png)
*Figure: Imported functions list, with set_UseShellExecute highlighted.*

The file also imported cryptographic functions: `CryptoStream`, `RijndaelManaged`, `CipherMode`, and `CreateDecryptor`. These show that the executable uses Rijndael (AES) encryption. Malware can use cryptography to encrypt communication or files, or for ransomware behaviour.

![](../cyber-security-101/assets/Pasted%20image%2020260813180649.png)
*Figure: Cryptographic functions in the import list — CipherMode, CreateDecryptor, and CryptoStream.*

### 5. Extracted strings with FLOSS

I used FLOSS to extract strings from the file:

```powershell
floss.exe .\windows.exe > windows.txt
```

The extracted strings included `CryptoStream`, `System.Security.Cryptography`, `RijndaelManaged`, `SymmetricAlgorithm`, `CipherMode`, `Rfc2898DeriveBytes`, `CreateDecryptor`, `REGEDIT`, and `Microsoft`. This confirmed the cryptography and Regedit-related strings inside the file.

![](../cyber-security-101/assets/Pasted%20image%2020260813181352.png)
*Figure: FLOSS string output showing CryptoStream, RijndaelManaged, CipherMode, and CreateDecryptor.*

### 6. Watched the process in Process Explorer

In Process Explorer, a process named `cobaltstrike.exe` was running with PID 1708. It was shown near `explorer.exe`, `procexp64.exe`, and `conhost.exe`.

![](../cyber-security-101/assets/Pasted%20image%2020260813182547.png)
*Figure: Process Explorer showing cobaltstrike.exe, PID 1708.*

I opened the properties of `cobaltstrike.exe` and checked the TCP/IP tab. It had a TCP connection in the `SYN_SENT` state to a remote address starting with `47.120.46.210`.

![](../cyber-security-101/assets/Pasted%20image%2020260813182607.png)
*Figure: cobaltstrike.exe TCP/IP properties showing a SYN_SENT connection to 47.120.46.210.*

### 7. Watched file, registry, and network activity in Process Monitor

In Process Monitor, I filtered the results to the suspicious process. The filter was: Process Name contains `cobalt`, then Include.

![](../cyber-security-101/assets/Pasted%20image%2020260813182945.png)
*Figure: Process Monitor filter — Process Name contains "cobalt".*

The filtered events for `cobaltstrike.exe` (PID 1708) showed:

- Repeated TCP Reconnect and TCP Disconnect events to `47.120.46.210`
- A ReadFile event for `C:\Windows\System32\msvcp_win.dll`
- A Process Create event for `C:\Windows\system32\WerFault.exe`
- Thread Exit and Process Exit events
- Registry events under `HKLM\System\CurrentControlSet\Services\bam\State\UserSettings\...`
- A CloseFile event for `C:\Users\Administrator\Desktop\Sample`

![](../cyber-security-101/assets/Pasted%20image%2020260813182932.png)
*Figure: Process Monitor events for cobaltstrike.exe, including repeated TCP connections to 47.120.46.210.*

### 8. Checked the entropy value

Entropy ranges from 0 to 8:

- Low entropy (about 0–4): data is more predictable or plain.
- Medium entropy (about 4–6): normal-looking data.
- High entropy (about 7–8): very random-looking data.

In malware analysis, high entropy can indicate packing or encryption, because packed or encrypted data looks random.

This file had an entropy of 7.999. That is at the top of the scale and supports the packing or encryption suspicion.

![](../cyber-security-101/assets/Pasted%20image%2020260813183300.png)
*Figure: Entropy value 7.999 for the sample.*

### 9. Checked the requested execution level in the manifest

`requestedExecutionLevel` tells Windows what privilege level a program requests:

- `asInvoker` — run with the same privileges as the user who launched it.
- `highestAvailable` — request the highest privileges available to the user.
- `requireAdministrator` — requires administrator privileges. Windows will prompt for elevation.

This file's manifest had `requestedExecutionLevel level="requireAdministrator"`. So the file asked for administrator privileges when run.

![](../cyber-security-101/assets/Pasted%20image%2020260813183456.png)
*Figure: Manifest showing requestedExecutionLevel set to requireAdministrator.*

### 10. Learned what an imphash is

An imphash (import hash) is a fingerprint of the functions a program imports. For example, a program may import `CreateFile`, `ReadFile`, and `WriteFile`. Those imported functions are used to create the imphash. Analysts can use it to group files that import the same functions.

For this sample, the imphash field showed n/a. The screenshot below shows an imphash value in the same tool view.

![](../cyber-security-101/assets/Pasted%20image%2020260813184217.png)
*Figure: Imphash field in the PE analysis tool.*

### 11. Defanged the suspicious IP address

A defanged IP address is written in a way that prevents accidentally connecting to it. The `.` is replaced with `[.]`.

Example:

```text
Normal:   192.168.1.10
Defanged: 192[.]168[.]1[.]10
```

The suspicious IP from this analysis, defanged, is:

```text
47[.]120[.]46[.]210
```

![](../cyber-security-101/assets/Pasted%20image%2020260813184916.png)
*Figure: Defanged IP address 47[.]120[.]46[.]210.*

### 12. Checked the network traffic to the C2 address

A C2 IP address is the IP address of a Command-and-Control (C2) server.

In the packet capture, the host `10.10.155.140` sent repeated TCP SYN packets to `47.120.46.210` on port 81. The packets were shown as TCP retransmissions. This matched the connection attempts seen in Process Explorer and Process Monitor.

![](../cyber-security-101/assets/Pasted%20image%2020260813190506.png)
*Figure: Repeated TCP SYN retransmissions from 10.10.155.140 to 47.120.46.210 on port 81.*

## Findings

**Verdict: malicious.** The sample was not Regedit. It was a packed .NET trojan using the Regedit name as cover.

### Identity did not match

- File: `windows.exe` in `C:\Users\Administrator\Desktop\Sample` — not `C:\Windows\System32`, where real Regedit lives.
- Size 2,004,480 bytes (1.91 MB), 64-bit GUI executable, .NET `v4.0.30319`, description `REGEDIT`, file version `6.3.9600.16384 (winblue_rtm)`.
- InternalName and OriginalFilename were both `etc-50-100=new.exe`, not `regedit.exe`.
- Version metadata was in Russian: `Редактор реестра` and `Операционная система Microsoft® Windows®`.
- SHA256: `e9627ebaac562067759681dceba8dde8d83b1d813af8181948c549e342f67c0e` (MD5 `9FDD4767DE5AEC8E577C1916ECC3E1D6`).

### Threat intelligence confirmed it

- VirusTotal: **58/72** vendors flagged it. Popular threat label `trojan.msil/barys`; categories trojan, dropper, miner; family labels msil, barys, cryp.
- Tags included `spreader`, `calls-wmi`, `detect-debug-environment`, `long-sleeps`, `obfuscated`, `executes-dropped-file`, `cve-2014-3931`, and `exploit`.

### Packing and capability indicators

- Entropy **7.999** (scale 0–8), rich header n/a, certificate n/a, 28 indicators, 102 imported functions, 23,914 strings. Together these point to a packed or encrypted file.
- Process-spawning imports: `set_UseShellExecute`, `Start`, `set_Arguments`, `set_CreateNoWindow`, `set_RedirectStandardOutput`, `GetTempPath`, `Sleep`, `FromBase64String`.
- AES imports: `CryptoStream`, `RijndaelManaged`, `CipherMode`, `CreateDecryptor`. FLOSS strings confirmed these plus `System.Security.Cryptography` and `Rfc2898DeriveBytes`.
- Manifest: `requestedExecutionLevel level="requireAdministrator"` — the file asked for admin rights on launch.

### Live behaviour

- Process Explorer: `cobaltstrike.exe`, PID 1708, TCP connection in `SYN_SENT` state to `47[.]120[.]46[.]210`.
- Process Monitor (filter: Process Name contains `cobalt`): repeated TCP Reconnect/Disconnect to the same IP, ReadFile on `C:\Windows\System32\msvcp_win.dll`, Process Create for `C:\Windows\system32\WerFault.exe`, and registry events under `HKLM\System\CurrentControlSet\Services\bam\State\UserSettings\...`.
- Packet capture: repeated TCP SYN retransmissions from `10.10.155.140` to `47[.]120[.]46[.]210` on **port 81** — consistent with repeated C2 connection attempts.

## Skills Demonstrated

- Static PE analysis: hashes, entropy, rich header, certificate, manifest, and version metadata.
- Import Address Table (IAT) review to judge capability (process spawning, AES cryptography).
- String extraction with FLOSS and cross-checking strings against imports.
- Threat-intelligence lookup on VirusTotal and reading threat labels, categories, and tags.
- Dynamic checks with Process Explorer and Process Monitor (process tree, TCP/IP tab, event filtering).
- Network evidence review from packet capture and safe indicator handling (defanging `47[.]120[.]46[.]210`).

## What I Learned

- A file name and description can lie. I should check the file location, internal name, and original file name.
- One indicator is not enough. A missing rich header is only a clue. I need to combine it with entropy, imports, strings, and behaviour.
- The IAT shows what a file can do. Process-spawning and AES functions are important clues.
- FLOSS helps extract strings that support what the import list shows.
- Process Explorer and Process Monitor show live behaviour, including network connections, file access, and registry access.
- Suspicious IP addresses should be written in defanged form, such as `47[.]120[.]46[.]210`, so nobody connects to them by mistake.
- An imphash is a fingerprint of imported functions and can help group similar files.

## Conclusion

This file was not a genuine Regedit tool. It used the Regedit name and Russian Microsoft metadata to look trusted, but its location, internal file name, missing rich header, very high entropy, administrator request, process-spawning and AES imports, VirusTotal detections, and repeated connection attempts to `47[.]120[.]46[.]210` all pointed to a malicious file. Static analysis and live process and network checks together gave a clear picture of the sample.
