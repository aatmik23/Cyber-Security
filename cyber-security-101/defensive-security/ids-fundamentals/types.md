# Types of IDS

## Overview

IDS types are classified on the basis of deployment and detection mode.

## Key Concepts

### Deployment Mode

**Host Intrusion Detection System (HIDS)**

- It is installed on the host computer.
- It detects threats on that particular host.
- It is hard to manage on a large network.

**Network Intrusion Detection System (NIDS)**

- It detects malicious activity within the whole network.
- It monitors the network traffic of all the hosts involved to detect suspicious activities.
- It provides a centralized view of all the detections inside the whole network.

![NIDS and HIDS deployment](../../assets/Pasted%20image%2020260811231601.png)

*Figure: NIDS sits behind the firewall and monitors traffic for several hosts. HIDS is installed on a single host behind the firewall.*

### Detection-Based IDS

#### Signature-Based IDS

- Each attack has its unique pattern. This pattern is known as a signature.
- Signatures are stored in a database. If the attack happens again in the future, the security administrator is alerted.
- It cannot detect a zero-day attack.

#### Anomaly-Based IDS

- It detects normal behavior first.
- It then detects any deviation from normal behaviour.
- It can also detect zero-day attacks.
- It generates many false positives, but it can be fine-tuned.

#### Hybrid IDS

- It uses both signature-based and anomaly-based detection.

## Key Takeaways

- By deployment, an IDS is HIDS (one host) or NIDS (whole network).
- By detection, an IDS is signature-based, anomaly-based, or hybrid.
- Signature-based IDS cannot detect zero-day attacks.
- Anomaly-based IDS can detect zero-day attacks, but it generates many false positives.
