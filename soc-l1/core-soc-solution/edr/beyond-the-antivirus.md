# Beyond the Antivirus: How EDR Sees an Attack

## Overview

A traditional antivirus mainly checks whether a file looks known or clean. An attacker can abuse legitimate Windows processes, so each single step may look clean. EDR watches the full chain of behaviour and raises an alert.

## Key Concepts

### What Is `svchost.exe`?

`svchost.exe` stands for **Service Host**. It is a legitimate Windows system process. Windows uses it to run background services, such as:

- Windows Update
- DHCP Client
- DNS Client
- Windows Firewall
- Remote Procedure Call (RPC)

Instead of giving every service its own executable, Windows can group several services under `svchost.exe`. Because it is trusted and always running, attackers like to hide inside it.

### Example Attack Chain

1. A user receives an email with a Word document. The document contains a malicious macro (VBA script).
2. The user downloads and opens the document.
3. The malicious macro runs silently and spawns another process.
4. The macro runs an obfuscated PowerShell command. It downloads a second-stage payload.
5. The payload is injected into a legitimate `svchost.exe` process.
6. The attacker gains remote access to the system.

The antivirus sees `Winword.exe` and `PowerShell.exe`, which are legitimate programs, so the activity "looks clean". EDR watches every step in the chain, from macro execution to the second-stage download and remote access, and triggers an alert.

![](../../../cyber-security-101/assets/Pasted%20image%2020260826164609.png)
*Figure: Attack chain from Winword.exe to remote access. The antivirus sees clean programs, while EDR watches each step and triggers an alert.*

## Key Takeaways

- Legitimate processes such as `svchost.exe`, Word and PowerShell can be abused by attackers.
- Checking single files is not enough. The full behaviour chain matters.
- EDR adds visibility across the whole chain, which is why it can alert where antivirus does not.
