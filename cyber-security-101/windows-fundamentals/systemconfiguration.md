# System Configuration and Advanced System Settings

## Overview

**System Configuration** (`MSConfig`) is used for advanced troubleshooting. Its main purpose is to help diagnose startup issues.

## Key Concepts

### System Configuration Tabs

- **General:** Select what devices and services Windows loads upon boot. The options are **Normal**, **Diagnostic**, or **Selective**.
- **Boot:** Boot options.
- **Services:** Lists all services configured for the system, regardless of their state (running or stopped). A service is a special type of application that runs in the background.
- **Startup:** Startup items.
- **Tools:** Additional system tools.

### Advanced System Settings

Advanced system settings are opened with **View advanced system settings**. They are used to control performance behaviour and system recovery.

The **Advanced** tab of System Properties has three sections: **Performance** (visual effects, processor scheduling, memory usage, and virtual memory), **User Profiles** (desktop settings related to your sign-in), and **Startup and Recovery** (system startup, system failure, and debugging information). There is also an **Environment Variables** button.

![System Properties Advanced tab](../assets/Pasted%20image%2020260731142937.png)

*Figure: The Advanced tab of System Properties, with Performance, User Profiles, and Startup and Recovery sections.*

### Virtual Memory and the Page File

A page file is used as extra virtual memory space when the physical RAM becomes full.

In the screenshot, Windows automatically manages the paging file size for all drives. Drive `C:` is system managed. The total paging file size shows a minimum allowed of 16 MB, a recommended size of 1401 MB, and 704 MB currently allocated.

![Virtual Memory settings showing system managed paging file](../assets/Pasted%20image%2020260731143037.png)

*Figure: Virtual Memory settings with the paging file size managed automatically by the system.*

### Startup and Recovery: Memory Dumps

Under Startup and Recovery, Windows can create a crash dump file whenever it encounters a critical error, such as a Blue Screen of Death.

![Write debugging information set to Automatic memory dump](../assets/Pasted%20image%2020260731143235.png)

*Figure: Debugging information is set to "Automatic memory dump", written to `%SystemRoot%\MEMORY.DMP`.*

Windows supports different dump types:

- Automatic memory dump
- Kernel memory dump
- Small memory dump (256 KB)
- Complete memory dump
- None

A **dump** is a copy of data taken from memory, a program, or a storage device for analysis, debugging, or backup. Security analysts use memory dumps to:

- Find malware.
- Recover passwords or encryption keys.
- Investigate crashes.
- Analyse running processes.

An **LSASS dump** is a copy of the memory of the `lsass.exe` process, which may contain credentials. This is a common technique in authorised penetration testing and incident response. It should only be performed on systems you own or have permission to test.

## Practical Steps / Commands

Run System Configuration with:

```text
MSConfig
```

## Key Takeaways

- MSConfig helps diagnose startup issues.
- The Services tab lists all services, running or stopped.
- The page file acts as extra virtual memory when RAM is full.
- Memory dumps help analysts investigate crashes and find malware.
