# User Account Control (UAC)

## Overview

**User Account Control (UAC)** protects the local user who has administrator privileges. It stops the session from running with elevated permissions all the time.

## Key Concepts

If a user runs as administrator when it is not required, the elevated privilege increases the risk of system compromise. It makes it easier for malware to infect the system.

With UAC, the current session does not run with elevated permissions. When an operation requiring higher-level privileges needs to execute, the user is prompted to confirm.

The screenshot shows the **Security** tab of a file's properties (`Wireshark-win64-3.4.5.exe` on the Administrator's Desktop). It lists who has permissions on the file. `SYSTEM` is allowed Full control, Modify, Read & execute, Read, and Write. The `Administrator` and `Administrators` accounts are also listed.

![Security tab of Wireshark installer properties showing permissions](../assets/Pasted%20image%2020260731130652.png)

*Figure: The Security tab shows file permissions for SYSTEM, Administrator, and Administrators.*

## Key Takeaways

- Running with administrator privileges all the time makes malware infection easier.
- UAC keeps the session non-elevated and prompts for confirmation when higher privileges are needed.
