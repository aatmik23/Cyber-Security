# FlareVM: Commonly Used Tools in an Investigation

## Overview

This note lists tools that are commonly used in an investigation. It explains the investigative value of each tool. It also shows examples of Process Monitor, PEStudio, and CFF Explorer in use.

## Key Concepts

| Tool | Investigative Value |
| --- | --- |
| Procmon | A helpful tool for tracking system activity, especially regarding malware research, troubleshooting, and forensic investigations. |
| Process Explorer | Allows you to see the parent-child relationship of a process, the DLLs loaded, and its path. |
| HxD | Malicious files can be examined or altered via hex editing. |
| Wireshark | Observing and investigating network traffic to look for unusual activity. |
| CFF Explorer | Can generate file hashes for integrity verification, authenticate the source of system files, and validate their validity. |
| PEStudio | Static analysis, or studying executable file properties without running the files. |
| FLOSS | Extracts and de-obfuscates all strings from malware programs using advanced static analysis techniques. |

![Table of tools and their investigative value](../../assets/Pasted%20image%2020260813164025.png)

*Figure: Table listing Procmon, Process Explorer, HxD, Wireshark, CFF Explorer, PEStudio, and FLOSS with the investigative value of each.*

### Process Monitor Example

Process Monitor shows system activity in real time. In the screenshot, `lsass.exe` (PID 804) reads files such as `C:\Windows\System32\samsrv.dll` and `C:\Windows\System32\lsasrv.dll`. Each operation shows a result of SUCCESS.

![Process Monitor showing lsass.exe file reads](../../assets/Pasted%20image%2020260813164240.png)

*Figure: Process Monitor showing lsass.exe reading samsrv.dll and lsasrv.dll, with SUCCESS results.*

### PEStudio Example

PEStudio shows the properties of an executable without running it. The sample shows hashes, file size, entropy of 7.999, a Microsoft.NET signature, and the description REGEDIT.

![PEStudio properties for the sample](../../assets/Pasted%20image%2020260813170356.png)

*Figure: PEStudio properties for the sample, including hashes, entropy 7.999, and description REGEDIT.*

PEStudio also lists the functions in the file. The sample has 102 functions.

![PEStudio functions list](../../assets/Pasted%20image%2020260813170529.png)

*Figure: PEStudio functions list for the sample, showing 102 functions.*

### CFF Explorer Example

CFF Explorer shows file information and hashes. The file `possible_medusa.txt` is a Portable Executable 32 file. Its size is 669.50 KB. The MD5 and SHA-1 hashes are shown.

![CFF Explorer file information](../../assets/Pasted%20image%2020260813170627.png)

*Figure: CFF Explorer showing possible_medusa.txt as a Portable Executable 32 file, with its size and MD5 and SHA-1 hashes.*

## Key Takeaways

- Use Procmon and Process Explorer to watch running processes.
- Use PEStudio and CFF Explorer to study a file without running it.
- Use Wireshark for network traffic, HxD for hex editing, and FLOSS for strings.
