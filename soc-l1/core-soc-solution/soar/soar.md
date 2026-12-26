# SOAR: Security Orchestration, Automation and Response

## Overview

A Security Orchestration, Automation and Response (SOAR) tool helps a SOC team handle repetitive alert work. It follows a playbook: a fixed set of steps, decisions and automated actions for a common alert type, such as phishing.

## Key Concepts

### Phishing Playbook

The phishing playbook starts when a suspected email is received and an investigation ticket is created. The playbook then checks whether the email contains URLs or attachments:

- If it contains neither, users are notified over Slack or other channels and the process ends.
- If it contains attachments, the hash is computed and sent to VirusTotal. If the hash is malicious, the emails are deleted. If not, an analyst manually analyses the email in a sandbox.
- If it contains URLs, the URL is sent to VirusTotal. If the URL is malicious, the emails are deleted. If not, the email goes to manual sandbox analysis.
- If manual analysis shows the email is malicious, the emails are deleted.
- The ticket is updated with the indicators of compromise (IOCs).

![](../../../cyber-security-101/assets/Pasted%20image%2020260828171105.png)
*Figure: Phishing playbook flow: check attachments and URLs with VirusTotal, analyse manually if needed, delete malicious emails and update the ticket with IOCs.*

A second, larger playbook shows the same idea at a bigger scale. Automated checks handle the clear cases. Analysts step in only at decision points that need human judgement, and the flow ends when the alert is resolved.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828171204.png)
*Figure: A larger SOAR playbook with automated steps and analyst decision points.*

## Key Takeaways

- SOAR automates repetitive triage steps using playbooks.
- Tools such as VirusTotal checks can run automatically before an analyst looks at the alert.
- Analysts still handle uncertain cases, such as manual sandbox analysis.
