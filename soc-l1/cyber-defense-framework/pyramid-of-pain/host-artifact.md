# Pyramid of Pain: Host Artifacts

## Objective

Understand host artifacts in the Pyramid of Pain and find the IP address a suspicious process communicated with.

## Tools Used

- Sandbox HTTP requests report
- Process tree view

## Key Concepts

At this level, the attacker feels more annoyed and frustrated if you can detect the attack. The attacker would need to circle back, change attack tools and methodologies, and spend more time and resources on adversary tools.

Host artifacts are the traces or observables attackers leave on the system, such as:

- Registry values
- Suspicious process execution
- Attack patterns or IOCs (Indicators of Compromise)
- Files dropped by malicious applications
- Anything exclusive to the current threat

## What I Did

1. Checked the HTTP requests made by the process `regidle.exe`.
2. Found the POST request to a United States IP address on port 8080.
3. Checked the process tree to see how `regidle.exe` was dropped and started.

## Findings

A process named **regidle.exe** made a POST request to a US-based IP address on port 8080. The IP address was **96.126.101.6:8080**. The request was marked malicious. Other `regidle.exe` and PowerShell requests in the list were also marked malicious or suspicious.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828224204.png)
*Figure: HTTP requests report. regidle.exe POSTs to 96.126.101.6:8080 in the US, marked malicious.*

The process tree shows the chain: `winword.exe` started first, WMI launched `powershell.exe` and `g_jugk.exe`, and `g_jugk.exe` dropped and started `regidle.exe`, tagged #EMOTET.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828224715.png)
*Figure: Process tree from winword.exe through WMI and g_jugk.exe to regidle.exe, tagged EMOTET.*

## What I Learned

- Host artifacts, such as dropped files and suspicious processes, are visible on the endpoint.
- The process tree explains how the malicious process arrived on the host.
- Detecting host artifacts forces the attacker to change tools and methods.

## Conclusion

`regidle.exe` was dropped by `g_jugk.exe` after a Word document and WMI activity, and it POSTed to 96.126.101.6 on port 8080. Host artifacts like these give defenders stronger detection than hashes alone.
