# Analysing a Malicious File in FlareVM

## Objective

Analyse a suspicious file from the `C:\Users\Administrator\Desktop\Sample` folder. The file is named **windows.exe**. Check its properties, functions, strings, process behaviour, and network activity.

## Tools Used

- PEStudio
- VirusTotal
- FLOSS
- Process Explorer
- Process Monitor
- Wireshark

## What I Did

1. I opened the sample in PEStudio and checked its properties. The file size was 2004480 bytes. The entropy was 7.999. The description was REGEDIT. The file type was executable and the CPU was 64-bit. The manifest requested administrator rights.

![PEStudio properties for windows.exe](../../assets/Pasted%20image%2020260813174947.png)

*Figure: PEStudio properties for the sample, including hashes, file size 2004480 bytes, entropy 7.999, and description REGEDIT.*

2. I checked the file hash on VirusTotal. 58 of 72 security vendors flagged the file as malicious. The popular threat label was trojan.msil/barys. The threat categories were trojan, dropper, and miner.

![VirusTotal detection result](../../assets/Pasted%20image%2020260813174901.png)

*Figure: VirusTotal result showing 58/72 vendors flagged the file as malicious, with the label trojan.msil/barys.*

3. I checked the version information and the rich header. The rich header was missing (n/a). The comments and company name were in Russian: "Редактор реестра" (Registry Editor) and "Операционная система Microsoft® Windows®". The original filename was `etc-50-100=new.exe`.

Think of it this way:

- **Windows Registry** is a huge database containing Windows settings.
- **Regedit** is the program you use to look inside and modify that database.
- REGEDIT tools are usually found in the **C:\Windows\System32** directory, rather than in the user's download location.

About the rich header:

- **Rich Header** contains information about the tools and compiler used to build a Windows PE file.
- A **missing rich header** can be a clue that the file was packed, modified, or obfuscated.
- It is **not proof of malware**. Use other indicators to confirm.
- The purpose of packing is to hide the original code and make static analysis harder.

Russian text in the file metadata is suspicious, primarily if the user or the organisation does not operate in a Russian-speaking environment.

![Missing rich header and Russian version information](../../assets/Pasted%20image%2020260813180301.png)

*Figure: PEStudio showing rich-header (n/a), Russian comments and company name, and original filename etc-50-100=new.exe.*

4. I checked the functions list. The functions tab lists the API calls that the file has imported. This is also known as the IAT (Import Address Table). The sample had 102 functions. I noted `set_UseShellExecute`, `Start`, `Sleep`, and `GetTempPath`.

`set_UseShellExecute` allows the process to use the operating system's shell to execute other processes. This is often seen in malware that spawns additional processes to carry out malicious actions.

![Imported functions in PEStudio](../../assets/Pasted%20image%2020260813180549.png)

*Figure: Functions list showing set_UseShellExecute, Start, Sleep, and GetTempPath among 102 functions.*

5. I looked for cryptography functions. I found `CipherMode`, `CreateDecryptor`, and `CryptoStream`.

![Cryptography functions in the functions list](../../assets/Pasted%20image%2020260813180649.png)

*Figure: Functions list with CipherMode, CreateDecryptor, and CryptoStream highlighted.*

6. I used FLOSS to extract strings from the file:

```powershell
floss.exe .\windows.exe > windows.txt
```

The strings included `CryptoStream`, `System.Security.Cryptography`, `RijndaelManaged`, `CipherMode`, `CreateDecryptor`, and `REGEDIT`.

`CryptoStream`, `RijndaelManaged`, `CipherMode`, and `CreateDecryptor` indicate that the executable uses cryptographic functions, specifically Rijndael (AES encryption). Malware may use cryptography to encrypt communication and files, or even implement ransomware functionality.

![FLOSS strings output](../../assets/Pasted%20image%2020260813181352.png)

*Figure: Extracted strings showing CryptoStream, RijndaelManaged, CipherMode, CreateDecryptor, and REGEDIT.*

7. I analysed the running process with Process Explorer. The process `cobaltstrike.exe` (PID 1708) was running under `explorer.exe`.

![Process Explorer process tree](../../assets/Pasted%20image%2020260813182547.png)

*Figure: Process Explorer showing cobaltstrike.exe with PID 1708 under explorer.exe.*

8. I opened the properties of `cobaltstrike.exe` and checked the TCP/IP tab. There was a TCP connection to `47.120.46.210` in the SYN_SENT state.

![Process Explorer TCP/IP tab](../../assets/Pasted%20image%2020260813182607.png)

*Figure: cobaltstrike.exe properties, TCP/IP tab, showing a TCP connection to 47.120.46.210 in SYN_SENT state.*

9. I checked the activity in Process Monitor. The process `cobaltstrike.exe` (PID 1708) made repeated TCP reconnect and disconnect operations to `47.120.46.210`. It also read `C:\Windows\System32\msvcp_win.dll` and created `C:\Windows\System32\WerFault.exe`.

![Process Monitor activity for cobaltstrike.exe](../../assets/Pasted%20image%2020260813182932.png)

*Figure: Process Monitor showing cobaltstrike.exe TCP reconnect and disconnect operations to 47.120.46.210.*

10. I filtered Process Monitor by process name. The filter condition was: Process Name contains `cobalt`, then Include.

![Process Monitor filter](../../assets/Pasted%20image%2020260813182945.png)

*Figure: Process Monitor filter set to include process names containing "cobalt".*

11. I checked the entropy value again. It was 7.999.

Entropy ranges from 0 to 8:

- **Low entropy (about 0–4)** — data is more predictable or plain.
- **Medium (about 4–6)** — normal-looking data.
- **High (about 7–8)** — very random-looking data.

In malware analysis, high entropy can indicate packing or encryption. Packed or encrypted data tends to look random.

![Entropy value in PEStudio](../../assets/Pasted%20image%2020260813183300.png)

*Figure: PEStudio properties with entropy 7.999 highlighted.*

12. I checked the manifest. The `requestedExecutionLevel` was `requireAdministrator`.

`requestedExecutionLevel` tells Windows what privilege level the program requests. Common values are:

- **`asInvoker`** — run with the same privileges as the user who launched it.
- **`highestAvailable`** — request the highest privileges available to the user.
- **`requireAdministrator`** — requires administrator privileges. Windows will prompt for elevation.

![Manifest requesting administrator rights](../../assets/Pasted%20image%2020260813183456.png)

*Figure: Manifest XML showing requestedExecutionLevel set to requireAdministrator.*

13. I checked the imphash of a sample. The imphash value was shown in PEStudio.

**Imphash** (imported hash) is a fingerprint of the functions a program uses. For example, a program may use `CreateFile`, `ReadFile`, and `WriteFile`. These imported functions are used to create an imphash.

![Imphash value in PEStudio](../../assets/Pasted%20image%2020260813184217.png)

*Figure: PEStudio properties with the imphash value highlighted.*

14. I noted the remote IP address in defanged form: `47[.]120[.]46[.]210`.

A **defanged IP address** is an IP address written in a way that prevents accidentally connecting to it. The `.` is replaced with `[.]`. For example, `192.168.1.10` becomes `192[.]168[.]1[.]10`.

![Defanged IP address](../../assets/Pasted%20image%2020260813184916.png)

*Figure: The IP address written in defanged form as 47[.]120[.]46[.]210.*

15. I checked the network traffic in Wireshark. The local host `10.10.155.140` sent repeated TCP SYN packets to `47.120.46.210` on port 81. Many packets were TCP retransmissions.

A **C2 IP address** is the IP address of a Command-and-Control (C2) server.

![Wireshark TCP traffic to the remote IP](../../assets/Pasted%20image%2020260813190506.png)

*Figure: Wireshark showing repeated TCP SYN and retransmission packets from 10.10.155.140 to 47.120.46.210 on port 81.*

## Findings

- The file pretended to be REGEDIT, but it was in the Sample folder on the Desktop. Real REGEDIT tools are usually in `C:\Windows\System32`.
- VirusTotal showed 58/72 vendors flagged the file as malicious. The label was trojan.msil/barys.
- The rich header was missing. The entropy was 7.999. Both can point to packing or obfuscation.
- The version information was in Russian. The original filename was `etc-50-100=new.exe`.
- The file imported `set_UseShellExecute` and cryptography functions such as `CryptoStream`, `RijndaelManaged`, `CipherMode`, and `CreateDecryptor`.
- The manifest requested administrator privileges.
- The running process `cobaltstrike.exe` tried to connect to `47.120.46.210`. Wireshark showed repeated SYN packets and retransmissions to port 81.

## What I Learned

- A missing rich header is a clue, not proof. It must be checked with other indicators.
- High entropy, near 8, can indicate packing or encryption.
- Function names and strings can show what a file may do, such as starting processes or using AES encryption.
- Process Explorer, Process Monitor, and Wireshark together show the process, its system activity, and its network traffic.
- Defanging an IP address, such as `47[.]120[.]46[.]210`, prevents accidental connections.

## Conclusion

The sample showed many malicious indicators. It used a false REGEDIT identity, requested administrator rights, and tried to connect to a remote IP address. Static checks in PEStudio and FLOSS, and dynamic checks in Process Explorer, Process Monitor, and Wireshark, all pointed in the same direction.
