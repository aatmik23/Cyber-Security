# Endpoint Detection and Response (EDR)

## Overview

Endpoint Detection and Response (EDR) is a security solution that monitors, detects and responds to advanced threats at the endpoint level. It gives visibility, detection and response in one tool.

## Key Concepts

### EDR Solutions in the Market

- [CrowdStrike Falcon](https://www.crowdstrike.com/wp-content/uploads/2022/03/crowdstrike-falcon-insight-data-sheet.pdf)
- [SentinelOne ActiveEDR](https://sentinelone.com/resources/datasheets/assets/usecase/sentinel-one-active-#page=1)
- [Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint)
- [OpenEDR](https://www.openedr.com/)
- [Symantec EDR](https://docs.broadcom.com/doc/endpoint-detection-and-response-atp-endpoint-en)

### Features of EDR

EDR has three main functions: visibility, detection and response.

![](../../../cyber-security-101/assets/Pasted%20image%2020260826163100.png)
*Figure: The three main EDR functions: visibility, detection and response.*

### Visibility

EDR collects detailed data from endpoints. This includes process changes, registry changes, file and folder changes, and user actions. It presents this information to the analyst in a structured format. The process tree view shows how processes spawned each other, for example `tor.exe`, `rar.exe`, `cmd.exe` and `sc.exe` in one chain.

![](../../../cyber-security-101/assets/Pasted%20image%2020260826163327.png)
*Figure: EDR process tree showing parent and child processes in one detection.*

### Detection

EDR lists detections with severity, detect time, name, tactic and technique, and the command line. This helps the analyst quickly see what happened and how serious it is.

![](../../../cyber-security-101/assets/Pasted%20image%2020260826163513.png)
*Figure: EDR detections list with severity, tactic, technique and command line for each detection.*

### Response

EDR also lets the analyst respond on the endpoint. For example, the Falcon Real Time Response console gives a remote shell on the host to run commands and scripts during investigation.

![](../../../cyber-security-101/assets/Pasted%20image%2020260826163658.png)
*Figure: Falcon Real Time Response console for running commands and scripts on an endpoint.*

### Limitation

EDR is a host-only security solution. It does not detect network-level threats.

## Key Takeaways

- EDR monitors, detects and responds to threats on endpoints.
- Its strength is detailed visibility: processes, registry, files and user actions in one place.
- EDR covers the host only, so network-level threats need other tools.
