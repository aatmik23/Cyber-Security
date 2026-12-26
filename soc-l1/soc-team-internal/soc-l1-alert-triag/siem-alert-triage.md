# SIEM Alert Triage for SOC L1

## Objective

Learn where alerts are managed, how to read an alert, how to prioritise the queue, and how to triage alerts to a verdict. Practise on a small alert queue.

## Tools Used

- SIEM alert management platform
- Threat intelligence lookup for file hashes

## Key Concepts

### Alert Management Platforms

| Solution | Examples | Description |
| --- | --- | --- |
| SIEM System | Splunk ES, Elastic | SIEMs have solid alert management capabilities and are a perfect choice for most SOC teams. |
| EDR or NDR | MS Defender, CrowdStrike | EDR and NDR provide their own alert dashboards, but it is preferred to use SIEM or SOAR. |
| SOAR System | Splunk SOAR, Cortex SOAR | Bigger SOC teams can use SOAR to aggregate and centralise alerts from multiple solutions. |
| ITSM System | Jira, TheHive | Some teams have a custom ticket management (ITSM) setup using a dedicated solution. |

![](../../../cyber-security-101/assets/Pasted%20image%2020260824215710.png)
*Figure: Alert management platforms: SIEM, EDR or NDR, SOAR and ITSM.*

### Alert Properties

Each alert row shows the time, name, severity, status, verdict and assignee. Opening an alert shows its description and fields.

![](../../../cyber-security-101/assets/Pasted%20image%2020260824220100.png)
*Figure: Alert list with an opened Double-Extension File Creation alert showing description and fields.*

| Property | Meaning | Notes |
| --- | --- | --- |
| Alert Assignee | Shows the analyst assigned, or who assigned themselves, to review the alert | The assignee can be called the alert owner and takes responsibility for their alerts |
| Alert Description | Explains what the alert is about | Usually covers the logic of the rule, why the activity can indicate an attack, and optionally how to triage the alert |
| Alert Fields | Provides the values on which the alert was triggered | For example affected hostname and entered command line, depending on the alert |

Context can change the verdict. For example, an unusual VPN login alert for M.Clark from Japan, when the expected country was the United States, was explained because she confirmed she was on vacation in Japan and had to access VPN to resolve an urgent issue. Not a threat.

![](../../../cyber-security-101/assets/Pasted%20image%2020260824220243.png)
*Figure: Unusual VPN login alert explained by the user being on vacation in Japan.*

### Alert Prioritisation

- **Filter the alerts:** Do not take an alert another analyst has already reviewed or is investigating. Only take new, unseen and unresolved alerts.
- **Sort by severity:** Start with critical, then high, medium and low. Critical alerts are much more likely to be real, major threats with more impact.
- **Sort by time:** Start with the oldest alerts. If two alerts are breaches, the older attacker is likely already dumping data, while the newcomer has just started discovery.

Taking an alert means assigning it to yourself and moving it to In Progress, for example the critical Potential Data Exfiltration alert.

![](../../../cyber-security-101/assets/Pasted%20image%2020260824220750.png)
*Figure: Edit Alert window assigning the Potential Data Exfiltration alert and setting it In Progress.*

### Alert Triage Workflow

The workflow is: prioritise and select the first alert, assign it to yourself, move it to In Progress, read the alert name and description, and note fields like host, IP or user. If an alert workbook is in place, follow its steps. Otherwise, investigate the activity in the SIEM. Then make the final verdict, decide whether to escalate to L2, add your alert comment, and move the alert to Closed.

![](../../../cyber-security-101/assets/Pasted%20image%2020260824220830.png)
*Figure: Alert triage workflow from prioritisation to verdict, escalation and closure.*

During triage:

- Understand who is under threat: the affected user, hostname, cloud, network or website.
- Note the action described in the alert, such as a suspicious login or malware.
- Review surrounding events for suspicious actions shortly before or after the alert.
- Use threat intelligence platforms or other resources to verify your thoughts.

## What I Did

I worked through the alert queue: a double-extension file creation, a potential data exfiltration, a GitHub repository download, an unusual VPN login location, and a brute force attack from external.

The queue showed the alerts with severity, status, verdict and assignee. The unusual VPN login was already closed as a false positive, because the user was on vacation and using VPN to download files. The GitHub download was low severity and awaiting action.

![](../../../cyber-security-101/assets/Pasted%20image%2020260824221323.png)
*Figure: Alert queue showing severities, statuses and verdicts.*

## Findings

The high-severity Double-Extension File Creation alert was on host LPT-HR-009. The process was `chrome.exe`, the user was S.Conway, and the target file was `C:\Users\S.Conway\Downloads\cats2025.mp4.exe`, downloaded from a free cat videos site. Double-extension files such as `.pdf.exe` or `.gif.lnk` are often used in phishing to trick users into opening a malicious executable.

![](../../../cyber-security-101/assets/Pasted%20image%2020260824221804.png)
*Figure: Double-Extension File Creation alert with host, user, target file and file MD5.*

Checking the file hash showed 50 of 70 security vendors flagged the file as malicious, with trojan and stealer labels. This confirms a true positive.

![](../../../cyber-security-101/assets/Pasted%20image%2020260824221831.png)
*Figure: Hash lookup result. 50 of 70 vendors flagged the file as malicious.*

The low-severity Download from GitHub Repository alert was for G.Chandler on LPT-IT-063, downloading the facebook/react repository over the developers VPN. GitHub stores many projects the IT team uses, so this was a false positive.

![](../../../cyber-security-101/assets/Pasted%20image%2020260824230756.png)
*Figure: GitHub download alert for G.Chandler downloading facebook/react.*

At the end, all five alerts were closed: Double-Extension File Creation and Bruteforce Attack from External as true positives, and Potential Data Exfiltration, Download from GitHub Repository and Unusual VPN Login Location as false positives.

![](../../../cyber-security-101/assets/Pasted%20image%2020260824231110.png)
*Figure: Final alert list. All alerts closed with true positive and false positive verdicts.*

## What I Learned

- Prioritise by status, severity and age before starting triage.
- Alert description and fields give the rule logic and the exact values to investigate.
- Context, such as a user on vacation, can turn a scary alert into a false positive.
- Threat intelligence on a hash can confirm a true positive quickly.

## Conclusion

L1 triage is a repeatable workflow: prioritise, assign, read, investigate with context and threat intelligence, decide, comment and close or escalate. In this queue, two alerts were true positives and three were false positives.
