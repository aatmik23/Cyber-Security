# Resource Monitor

## Overview

**Resource Monitor** (`resmon`) is one of the tools available through the System Configuration panel. It shows how processes use system resources.

## Key Concepts

Resource Monitor displays per-process and aggregate CPU, memory, disk, and network usage information. It also shows which processes are using individual file handles and modules.

Advanced filtering allows users to isolate the data related to one or more processes, either applications or services. From the user interface, users can start, stop, pause, and resume services, and close unresponsive applications.

It also includes a process analysis feature. This can help identify deadlocked processes and file locking conflicts, so the user can attempt to resolve the conflict instead of closing an application and potentially losing data.

The main sections are:

- **CPU**
- **Disk**
- **Network**
- **Memory**

In the screenshot, the Overview tab shows all four sections together. CPU usage is 4%, disk I/O is 0 KB/sec, network I/O is 43 Kbps, and 51% of physical memory is used. Each section lists processes by image name and PID.

![Resource Monitor Overview tab with CPU, Disk, Network, and Memory sections](../assets/Pasted%20image%2020260731174833.png)

*Figure: Resource Monitor's Overview tab shows CPU, Disk, Network, and Memory usage per process.*

## Practical Steps / Commands

Run Resource Monitor with:

```text
resmon
```

## Key Takeaways

- Resource Monitor shows CPU, memory, disk, and network use per process.
- Filtering isolates the data for one or more processes.
- Process analysis helps find deadlocked processes and file locking conflicts.
