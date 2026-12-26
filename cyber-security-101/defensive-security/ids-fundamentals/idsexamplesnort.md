# IDS Example: Snort

## Overview

Snort is an example of an IDS. It uses signature-based and anomaly-based detection to identify known threats.

You can also configure Snort to detect specific types of network traffic. This covers traffic not covered by the default rule files.

## Key Concepts

### Modes of Snort

![Three modes of Snort](../../assets/Pasted%20image%2020260811234020.png)

*Figure: The three modes of Snort: Packet Sniffer Mode, Packet Logging Mode, and NIDS Mode.*

| Mode | Description | Use Case |
| ---- | ----------- | -------- |
| **Packet Sniffer** | Captures and displays packets without analyzing them. | Network troubleshooting and monitoring. |
| **Packet Logging** | Captures network traffic and saves it as PCAP for later analysis. | Forensics and investigating past attacks. |
| **NIDS** | Monitors traffic in real time and uses rules/signatures to detect threats and generate alerts. | Real-time threat detection. |

## Key Takeaways

- Snort uses signature-based and anomaly-based detection.
- Custom rules can detect traffic that default rule files do not cover.
- Snort has three modes: Packet Sniffer, Packet Logging, and NIDS.
