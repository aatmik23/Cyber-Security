# SIEM Alert Triage

**Author:** Aatmik Mishra
**Lab:** TryHackMe — SIEM alert triage

| Item | Detail |
|---|---|
| Lab | TryHackMe — SIEM alert triage |
| Tools | SIEM alert management platform (lab), threat intelligence platform |
| Skills demonstrated | Alert prioritisation, L1 triage workflow, alert-field analysis, threat-intelligence verification, true/false positive verdicts, escalation judgement |
| Verdict | 5 alerts closed — 2 true positives, 3 false positives |

## Objective

To learn how a SOC analyst reviews SIEM alerts. The goal was to understand alert properties, prioritise alerts in the right order, triage each alert, and give a final verdict of true positive or false positive.

## Tools Used

- SIEM alert management platform in the TryHackMe lab
- Threat intelligence platform, to check a file hash
- Alert management platforms studied in the lab: SIEM systems (Splunk ES, Elastic), EDR or NDR (MS Defender, CrowdStrike), SOAR systems (Splunk SOAR, Cortex SOAR), and ITSM systems (Jira, TheHive)

![](../cyber-security-101/assets/Pasted%20image%2020260824215710.png)
*Figure: Alert management platforms — SIEM, EDR/NDR, SOAR, and ITSM, with examples.*

## What I Did

1. **I studied the alert properties.** Each alert shows the time, name, severity, status, verdict, and assignee. The assignee is the analyst assigned to review the alert, also called the alert owner. The assignee takes responsibility for their alerts. Below the alert, the description explains what the alert is about. It covers the logic of the rule that generated the alert, why the activity can indicate an attack, and sometimes how to triage the alert. The alert fields give the values on which the alert was triggered, such as the affected hostname or the entered command line, and analysts' comments.

![](../cyber-security-101/assets/Pasted%20image%2020260824220100.png)
*Figure: Alert list with numbered properties — time, name, severity, status, verdict, assignee, description, and alert fields.*

2. **I learned how to prioritise alerts.** First, filter the alerts. I should not take an alert that another analyst has already reviewed or is already investigating. I should only take new, unseen, and unresolved alerts. Next, sort by severity. Start with critical alerts, then high, medium, and finally low. Detection engineers design rules so that critical alerts are much more likely to be real, major threats. They also cause much more impact than medium or low alerts. Last, sort by time. Start with the oldest alerts and end with the newest. If both alerts are about two breaches, the hacker from the older breach is likely already dumping data. The newcomer has just started discovery.

3. **I assigned an alert to myself and moved it to "In Progress".** The "Potential Data Exfiltration" alert was critical. I set the assignee to myself as an L1 analyst and set the status to "In Progress". The verdict was still "None" at this stage.

![](../cyber-security-101/assets/Pasted%20image%2020260824220750.png)
*Figure: Edit Alert panel — Potential Data Exfiltration, assigned to me (L1), status In Progress, severity Critical.*

4. **I followed the alert triage workflow.** Prioritise the alerts and select the first one. Assign the alert to yourself. Move it to "In Progress". Read the alert name and description. Note the alert fields, like host, IP, or user. If an alert workbook is in place, follow the steps in the workbook. If not, investigate the activity in the SIEM. Then make the final verdict. If the alert needs escalation, escalate it to L2. If not, add the alert comment and move the alert to "Closed".

![](../cyber-security-101/assets/Pasted%20image%2020260824220830.png)
*Figure: Alert triage workflow, from prioritising alerts to closing or escalating to L2.*

5. **I triaged each alert with the same basic checks.** Understand who is under threat, like the affected user, hostname, cloud, network, or website. Note the action described in the alert, like a suspicious login or malware. Review surrounding events, looking for suspicious actions shortly before or after the alert. Use threat intelligence platforms or other available resources to verify my thoughts.

6. **I reviewed the alert queue.** The queue had five alerts from 21 March 2025. "Double-Extension File Creation" was high severity and awaiting action. "Potential Data Exfiltration" was critical and in progress with me. "Download from GitHub Repository" was low severity and awaiting action. "Unusual VPN Login Location" was medium severity, already closed as a false positive by T. Ross (L1). "Bruteforce Attack from External" was medium severity, already closed as a true positive by J. Adams (L2).

![](../cyber-security-101/assets/Pasted%20image%2020260824221323.png)
*Figure: Alert queue with five alerts, their severities, statuses, verdicts, and assignees.*

7. **I checked the "Unusual VPN Login Location" alert.** The user accessed the corporate VPN from a first-seen location. This login may indicate that the user's account is compromised. The source user was M. Clark, the login country was Japan, and the expected country was the United States. The comment confirmed that M. Clark, the corporate CFO, was currently on vacation in Japan. She had to access the VPN from her laptop at that time to resolve an urgent issue. It was not a threat. We confirmed the user was using VPN while on vacation, so the activity, including downloading files, had a normal explanation. This was a false positive.

![](../cyber-security-101/assets/Pasted%20image%2020260824220243.png)
*Figure: Unusual VPN login details — M. Clark logged in from Japan while on vacation; confirmed not a threat.*

8. **I investigated the "Double-Extension File Creation" alert.** This rule detects the creation of a double-extension file like `*.pdf.exe` or `*.gif.lnk`. Hackers often use these files in phishing attacks to trick users into opening a malicious executable. The host was LPT-HR-009. The process was chrome.exe and the process user was S. Conway. The target file was `C:\Users\S.Conway\Downloads\cats2025.mp4.exe`. The file came from `https://freecatvideoshd.monster/cats2025.mp4.exe`. I noted the file MD5 hash, `14d8486f3f63875ef93cfd240c5dc10b`, for checking.

![](../cyber-security-101/assets/Pasted%20image%2020260824221804.png)
*Figure: Double-Extension File Creation alert in progress, with the file MD5 hash highlighted.*

9. **I checked the file on a threat intelligence platform.** 50 out of 70 security vendors flagged the file as malicious. The popular threat label was `trojan.msil/lummastealer`. The threat categories were trojan, spyware, and virus. This confirmed the file was malicious.

![](../cyber-security-101/assets/Pasted%20image%2020260824221831.png)
*Figure: Threat intelligence result — 50/70 security vendors flagged the file as malicious, labelled trojan.msil/lummastealer.*

10. **I investigated the "Download from GitHub Repository" alert.** This rule detects any download from GitHub. GitHub stores many projects that the IT team uses. It also stores malicious scripts and exploits that users must not download. The accessed URL was `https://github.com/facebook/react`. The source user was G. Chandler. The source host was LPT-IT-063. The source network was VPN/DEVELOPERS.

![](../cyber-security-101/assets/Pasted%20image%2020260824230756.png)
*Figure: Download from GitHub Repository alert — G. Chandler accessed github.com/facebook/react from the VPN/DEVELOPERS network.*

11. **I closed the alerts with a final verdict for each one.**

![](../cyber-security-101/assets/Pasted%20image%2020260824231110.png)
*Figure: Final alert list — all five alerts closed with their verdicts.*

## Findings

| Alert | Severity | Verdict | Assignee |
| --- | --- | --- | --- |
| Double-Extension File Creation | High | True Positive | You (L1) |
| Potential Data Exfiltration | Critical | False Positive | You (L1) |
| Download from GitHub Repository | Low | False Positive | You (L1) |
| Unusual VPN Login Location | Medium | False Positive | T. Ross (L1) |
| Bruteforce Attack from External | Medium | True Positive | J. Adams (L2) |

All five alerts were from 21 March 2025 and all were closed with a verdict.

### True positives (2)

- **Double-Extension File Creation** (High, 13:58, You L1) — host LPT-HR-009, user S. Conway, process chrome.exe. File `C:\Users\S.Conway\Downloads\cats2025.mp4.exe` from `https://freecatvideoshd.monster/cats2025.mp4.exe`. MD5 `14d8486f3f63875ef93cfd240c5dc10b`. Threat intelligence: **50/70** vendors flagged it, label `trojan.msil/lummastealer`, categories trojan, spyware, virus. Verdict: true positive.
- **Bruteforce Attack from External** (Medium, 11:53, J. Adams L2) — closed as a true positive.

### False positives (3)

- **Potential Data Exfiltration** (Critical, 13:30, You L1) — taken first because critical severity comes first. Closed as a false positive after investigation.
- **Download from GitHub Repository** (Low, 13:02, You L1) — G. Chandler on LPT-IT-063, network VPN/DEVELOPERS, URL `https://github.com/facebook/react`. A normal developer download. False positive.
- **Unusual VPN Login Location** (Medium, 12:40, T. Ross L1) — M. Clark logged in from Japan; expected country was the United States. She is the CFO, was on vacation in Japan, and confirmed she used the VPN herself for an urgent issue. False positive.

The lesson in the numbers: the only critical alert was a false positive, and a high-severity alert was the real malware. Severity sets the order of work. Evidence sets the verdict.

## Skills Demonstrated

- Alert prioritisation: filter out alerts already owned, then sort by severity (critical first), then oldest first.
- L1 triage workflow: assign, move to "In Progress", read description and fields, investigate surrounding events, verdict, close or escalate to L2.
- Alert-field analysis: host, user, process, file path, URL, and hash.
- Threat-intelligence verification of a file hash before giving a verdict.
- Clear true positive / false positive decisions with the evidence stated for each alert.

## What I Learned

- An alert has fixed properties: time, name, severity, status, verdict, assignee, description, and fields. Reading these first gives the full picture.
- Alert prioritisation follows a simple order. Filter out alerts already reviewed or being investigated. Then sort by severity, critical first. Then sort by time, oldest first.
- Triage means checking who is affected, what action happened, and what events happened around the alert.
- A suspicious-looking alert can be a false positive. A VPN login from a new country was explained by the user being on vacation.
- Threat intelligence helps confirm a verdict. A file hash check showed 50 out of 70 vendors flagged the file as malicious.
- Every alert needs a clear final verdict and status before it is closed. If needed, the alert is escalated to L2.

## Conclusion

I triaged the alerts in the SIEM lab using a fixed workflow: prioritise, assign, move to "In Progress", read the description and fields, investigate, and close with a verdict. Two alerts were true positives, including a malicious double-extension file confirmed by threat intelligence. Three alerts were false positives, including a VPN login explained by the user being on vacation. This lab showed me the daily alert triage work of a SOC L1 analyst.
