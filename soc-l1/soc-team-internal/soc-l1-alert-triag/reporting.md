# Alert Reporting and Communication

## Overview

Good reporting makes an alert easy for the next analyst to understand. A report should answer the five Ws, and difficult communication cases should follow clear rules.

## Key Concepts

### Report Formatting: The Five Ws

- **Who:** Which user logs in, runs the command, or downloads the file.
- **What:** What exact action or event sequence was performed.
- **When:** When exactly the suspicious activity started and ended.
- **Where:** Which device, IP, or website was involved in the alert.
- **Why:** The most important W: the reasoning for your final verdict.

### Reporting Examples

In the first example, `m.boslan@tryhackme[.]thm` shared a sensitive document outside the organisation. The alert "Sensitive Document Share to External" was a true positive. Martin Boslan from the HR Department shared the "Employee Records (Updated)" spreadsheet to an unidentified Protonmail address, and the incident had to be reported to the Compliance team.

![](../../../cyber-security-101/assets/Pasted%20image%2020260825184746.png)
*Figure: Sensitive document share alert. m.boslan shared Employee Records to an external Protonmail address.*

In the second example, an email marked as phishing after delivery had the sender `support@microsoft[.]com`. The subject was "Important Update: Microsoft Teams Pricing Increase", the recipient was Eddie Huffman, and the attached file was `REPORT.rar`. The email failed SPF and DKIM checks.

![](../../../cyber-security-101/assets/Pasted%20image%2020260825185030.png)
*Figure: Phishing email alert. Sender support@microsoft[.]com, attachment REPORT.rar, SPF and DKIM failed.*

The analyst comment records who received the email, when, what it contained, and why the sender could not be properly authenticated. This covers the five Ws in a short comment.

![](../../../cyber-security-101/assets/Pasted%20image%2020260825190047.png)
*Figure: Analyst comment for the phishing email, covering who, when, what and why.*

Another example is a spike of domain discovery commands on host DMZ-MSEXCHANGE-2013. The comment records the time, host, account, the commands run, and what they appear to involve: host identification, privilege enumeration, Domain Admin group enumeration and domain controller discovery.

![](../../../cyber-security-101/assets/Pasted%20image%2020260825191120.png)
*Figure: Analyst comment for domain discovery commands on DMZ-MSEXCHANGE-2013.*

### Communication Cases

- **You need to escalate an urgent, critical alert, but L2 is unavailable and does not respond for 30 minutes.** Ensure you know where to find emergency contacts. First try to call L2, then L3, and finally your manager.
- **The alert about Slack/Teams account compromise requires you to validate the login with the affected user.** Do not contact the user through the breached chat. Use alternative contact methods like a phone call.
- **You receive an overwhelming number of alerts in a short period, some of them critical.** Prioritise the alerts according to the workflow, but inform your L2 on shift about the situation.
- **After a few days, you realise you misclassified an alert and likely missed a malicious action.** Immediately reach out to your L2 explaining your concerns. Threat actors can be silent for weeks before impact.
- **You cannot complete alert triage because logs are not parsed correctly or are not searchable.** Do not skip the alert. Investigate what you can and report the issue to your L2 on shift or SOC engineer.

## Key Takeaways

- Every report should answer who, what, when, where and why. Why is the most important.
- Defang indicators in comments, for example `support@microsoft[.]com`.
- In difficult cases, escalate early and never use a possibly compromised channel to contact the user.
