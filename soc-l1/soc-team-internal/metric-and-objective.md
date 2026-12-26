# SOC Metrics and Objectives

## Overview

SOC metrics measure how much work the team receives, how much of it is noise, and how fast threats are detected, acknowledged and responded to. Triage metrics are usually agreed in a Service Level Agreement (SLA).

## Key Concepts

### Core Metrics

| Metric | Formula | Measures |
| --- | --- | --- |
| Alerts Count | `AC = Total Count of Alerts Received` | Overall load of SOC analysts |
| False Positive Rate | `FPR = False Positives / Total Alerts` | Level of noise in the alerts |
| Alert Escalation Rate | `AER = Escalated Alerts / Total Alerts` | Experience of L1 analysts |
| Threat Detection Rate | `TDR = Detected Threats / Total Threats` | Reliability of the SOC team |

### Triage Metrics and SLA

Triage targets are commonly grouped into a **Service Level Agreement (SLA)**: a document signed between the internal team and company management, or by the managed SOC provider (MSSP) and its customers. The agreement usually requires quick threat detection, measured by MTTD, prompt acknowledgement by L1, measured by MTTA, and prompt response to the threat, such as isolating the device or securing the breached account, measured by MTTR.

The timeline runs from the malicious event, to the SOC receiving the SIEM or EDR alert, to the L1 analyst starting triage, through escalation and other workflows, until the SOC fully mitigates the breach.

![](../../cyber-security-101/assets/Pasted%20image%2020260825232007.png)
*Figure: Incident timeline showing MTTD, MTTA, internal processes and MTTR.*

| Metric | Common SLA | Description |
| --- | --- | --- |
| SOC Team Availability | 24/7 | Working schedule of the SOC team, often Monday-Friday (8/5) or 24/7 mode |
| Mean Time to Detect (MTTD) | 5 minutes | Average time between the attack and its detection by SOC tools |
| Mean Time to Acknowledge (MTTA) | 10 minutes | Average time for L1 analysts to start triage of the new alert |
| Mean Time to Respond (MTTR) | 60 minutes | Average time taken by SOC to actually stop the breach from spreading |

### Improvement Metrics

| Issue | Recommendations |
| --- | --- |
| False Positive Rate over 80% | Your team receives too much noise in the alerts. Try to: 1. Exclude trusted activities like system updates from detection rules. 2. Consider automating alert triage for the most common alerts using SOAR or custom scripts. |
| Mean Time to Detect over 30 min | Your team detects a threat with a high delay. Try to: 1. Contact SOC engineers to make detection rules run faster or at a higher rate. 2. Check if SIEM logs are collected in real time, without a 10-minute delay. |
| Mean Time to Acknowledge over 30 min | L1 analysts start alert triage with a high delay. Try to: 1. Ensure analysts are notified in real time when a new alert appears. 2. Evenly distribute alerts in the queue between analysts on shift. |
| Mean Time to Respond over 4 hours | The SOC team cannot stop the breach in time. Try to: 1. As L1, do everything possible to quickly escalate threats to L2. 2. Ensure the team has documented what to do during different attack scenarios. |

## Key Takeaways

- Core metrics show load, noise, escalation and detection reliability.
- MTTD, MTTA and MTTR measure speed at each stage and are set in the SLA.
- Each bad metric has a practical fix, from tuning rules to faster escalation.
