# People in a SOC

## Overview

A SOC team has defined roles, from the CISO to SOC analysts and engineers. Analysts triage alerts, report them, and support incident response and forensics. Technology such as SIEM, EDR, and firewalls supports this work.

## Key Concepts

### SOC Team Structure

![SOC team structure](../../assets/Pasted%20image%2020260808235325.png)

*Figure: SOC structure: the CISO above the SOC Manager, who manages SOC Analysts at Levels 1, 2, and 3, a Security Engineer, and a Detection Engineer.*

### Alert Triage

![The 5 Ws of alert triage](../../assets/Pasted%20image%2020260808235816.png)

*Figure: The 5 Ws used in alert triage: Who, What, Where, When, and Why.*

The example alert is: **Malware detected on Host: GEORGE PC**.

| 5 Ws | Answers |
| ---- | ------- |
| What? | A malicious file was detected on one of the hosts inside the organization's network. |
| When? | The file was detected at 13:20 on June 5, 2024. |
| Where? | The file was detected in the directory of the host: "GEORGE PC". |
| Who? | The file was detected for the user George. |
| Why? | After the investigation, it was found that the file was downloaded from a pirated software-selling website. The investigation with the user revealed that they downloaded the file as they wanted to use a software for free. |

### Reporting

The detected harmful alerts need to be escalated to higher-level analysts for a timely response and resolution. These alerts are escalated as tickets and assigned to the relevant people. The report should discuss all the 5 Ws along with a thorough analysis. Screenshots should be used as evidence of the activity.

### Incident Response and Forensics

High-level teams initiate an incident response. A few times, a detailed forensics activity also needs to be performed. This forensic activity aims to determine the incident's root cause by analyzing the artifacts from a system or network.

### Technology

- **SIEM (Security Information and Event Management):** This tool collects logs from various network devices, referred to as log sources. Detection rules are configured in the SIEM solution. The solution provides detections after correlating them with multiple log sources. It alerts us in case of a match with any of the rules. Some solutions surpass this rule-based detection analysis. They provide user behavior analytics and threat intelligence capability. Machine learning algorithms support this to enhance the detection capabilities.
- **EDR (Endpoint Detection and Response):** Provides detailed real-time and historical visibility of the devices' activities.
- **Firewalls:** Function purely for network security. A firewall acts as a barrier between your internal and external networks, such as the Internet.

![Other security tools mentioned](../../assets/Pasted%20image%2020260809000720.png)

*Figure: A cropped screenshot from the original note mentioning other tools such as Antivirus, EPP, IDS/IPS, XDR, and SOAR.*

## Key Takeaways

- The SOC Manager manages Level 1, 2, and 3 analysts, a Security Engineer, and a Detection Engineer, under the CISO.
- Alert triage answers the 5 Ws: Who, What, Where, When, and Why.
- Harmful alerts are escalated as tickets with a report and screenshot evidence.
- SIEM, EDR, and firewalls are key SOC technologies.
