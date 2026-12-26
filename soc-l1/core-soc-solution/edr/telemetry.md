# EDR Telemetry

## Overview

EDR agents collect different data from endpoints and push it to the EDR console. This data is called telemetry. Telemetry is the black box of an endpoint. It holds everything needed for detection and investigation.

## Key Concepts

### Process Executions and Terminations

EDR tracks all running and idle processes. This helps identify suspicious parent-child process relationships, suspicious executables starting a process, and malware payloads.

### Network Connections

All network connections from the endpoint are monitored. This helps identify connections to suspicious servers, unusual port usage, data exfiltration, and lateral movement inside the network.

### Command Line Activity

EDR captures all commands executed on the endpoint, for example in CMD and PowerShell. This helps identify malicious command execution and obfuscated PowerShell scripts, which a traditional antivirus often misses.

### File and Folder Modifications

Threat actors modify files and folders during data staging, ransomware execution and malicious file dropping. EDR tracks these changes.

### Registry Modifications

The registry holds a lot of information about the configuration of a Windows system. Many registry changes happen during malicious activity, and EDR monitors most of them.

## Key Takeaways

- Telemetry is the raw data EDR collects from the endpoint.
- Processes, network connections, command lines, files and registry changes are the main telemetry types.
- Good telemetry is what makes detection and investigation possible.
