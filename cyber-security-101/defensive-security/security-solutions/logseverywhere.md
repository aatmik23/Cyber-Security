# Logs Everywhere: Log Sources and Their Problems

## Overview

Log sources are mainly divided into two categories: host-centric log sources and network-centric log sources. Together, they constantly create numerous logs in a network.

## Key Concepts

### 1. Host-Centric Log Sources

These log sources capture events that occurred within or related to the host. Devices that generate host-centric logs include Windows, Linux, and servers. Some examples of host-centric logs are:

- A user accessing a file.
- A user attempting to authenticate.
- A process execution activity.
- A process adding, editing, or deleting a registry key or value.
- PowerShell execution.

### 2. Network-Centric Log Sources

Network-related logs are generated when the hosts communicate with each other or access the internet to visit a website. Devices that generate network-centric logs are firewalls, IDS/IPS, and routers. Some examples of network-centric logs are:

- SSH connection.
- A file being accessed via FTP.
- Web traffic.
- A user accessing the company's resources through VPN.
- Network file sharing activity.

### Problems with Logs

- **Numerous log sources:** Many devices generate huge numbers of logs, making investigation difficult.
- **No centralization:** Logs are stored on different machines, so analysts must check each device separately.
- **Limited context:** A single log may look harmless, but combining logs can reveal an attack.
- **Limited analysis:** Too many logs make manual analysis difficult and easy to miss threats.
- **Format issues:** Different devices generate logs in different formats, making analysis harder.

**Solution:** A centralized SIEM can collect, correlate, and analyze logs from multiple sources.

## Key Takeaways

- Host-centric logs come from hosts. Network-centric logs come from network devices and communication.
- Logs are numerous, scattered, and in different formats.
- A centralized SIEM is the solution to collect, correlate, and analyze logs.
