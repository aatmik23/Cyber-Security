# Incident Response Techniques and Tools

## Overview

This note covers the tools used in incident response, and the difference between playbooks and runbooks.

## Key Concepts

### Tools

- **SIEM:** The Security Information and Event Management solution collects all important logs in one centralized location. It correlates them to identify incidents.
- **AV (Antivirus):** Detects known malicious programs in a system. It regularly scans your system for these.
- **EDR:** Endpoint Detection and Response is deployed on every system. It protects against some advanced-level threats. It can also contain and eradicate the threat.

### Playbooks and Runbooks

**Playbooks** are the guidelines for a comprehensive incident response. For an email incident, the playbook steps in the notes are:

- Notify all the stakeholders of the email incident.
- Determine if the email was malicious by conducting header and body analysis of the email.
- Look for any attachments with the email and analyze them.
- Determine if anybody opened the attachments.
- Isolate the infected systems from the network.
- Block the email sender.

**Runbooks**, on the other hand, are the detailed, step-by-step execution of specific steps during different incidents.

## Key Takeaways

- SIEM centralizes and correlates logs to identify incidents.
- Antivirus detects known malicious programs.
- EDR protects endpoints and can contain and eradicate threats.
- A playbook gives guidelines. A runbook gives detailed step-by-step execution.
