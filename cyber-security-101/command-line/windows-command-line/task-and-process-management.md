# Task and Process Management Commands

## Overview

Command Prompt commands list running tasks, filter them, and end processes. Other commands check disks, list drivers, repair system files, and shut down or restart the computer.

## Key Concepts

### `tasklist`

`tasklist` lists running tasks with their image name, PID, session name, session number, and memory usage.

![tasklist output listing running processes](../../assets/Pasted%20image%2020260802005434.png)

*Figure: `tasklist` lists processes such as System Idle Process, System, Registry, and csrss.exe with their PIDs.*

To search for tasks related to `sshd.exe`, filter by image name:

```text
tasklist /FI "imagename eq sshd.exe"
```

`/FI` filters where the image name equals `sshd.exe`. The screenshot shows three `sshd.exe` processes with PIDs 1656, 2640, and 804.

![tasklist filtered for sshd.exe](../../assets/Pasted%20image%2020260802005618.png)

*Figure: `tasklist /FI "imagename eq sshd.exe"` shows three sshd.exe processes and their PIDs.*

### `taskkill`

End a process by its PID:

```text
taskkill /PID target_pid
```

### System Check Commands

- `chkdsk` checks the file system and disk volumes for errors and bad sectors.
- `driverquery` displays a list of installed device drivers.
- `sfc /scannow` scans system files for corruption and repairs them if possible.

### Viewing Text Files

- Display text files: `more file.txt`
- Pipe long output to view it page by page: `some_command | more`

### Shutdown Commands

| Command | Action |
|---|---|
| `shutdown /s` | Shut down the computer |
| `shutdown /r` | Restart the computer |
| `shutdown /l` | Log off the current user |
| `shutdown /a` | Abort a pending shutdown or restart |

## Practical Steps / Commands

```text
tasklist                              :: list running tasks
tasklist /FI "imagename eq sshd.exe"  :: filter tasks by image name
taskkill /PID target_pid              :: end a process by PID
chkdsk                                :: check disk for errors
driverquery                           :: list installed drivers
sfc /scannow                          :: scan and repair system files
shutdown /s                           :: shut down
shutdown /r                           :: restart
shutdown /l                           :: log off
shutdown /a                           :: abort a pending shutdown
```

## Key Takeaways

- `tasklist` shows running processes and `/FI` filters them.
- `taskkill /PID` ends a process.
- `chkdsk`, `driverquery`, and `sfc /scannow` check disks, drivers, and system files.
- `shutdown` options control shutdown, restart, logoff, and aborting a shutdown.
