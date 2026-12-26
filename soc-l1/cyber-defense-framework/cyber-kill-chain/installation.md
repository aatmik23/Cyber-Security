# Cyber Kill Chain: Installation

## Overview

In the Installation stage, the attacker installs malware or a backdoor on the target system. The goal is persistent access that survives restarts and stays hidden.

## Key Concepts

### Backdoors

A backdoor lets an attacker bypass security measures and hide the access. A backdoor is also known as an access point. Examples include installing a **web shell** on a web server, or a tool such as Meterpreter on a host.

### Windows Services

Attackers create or modify Windows services for persistence. This technique is [T1543.003](https://attack.mitre.org/techniques/T1543/003/) in MITRE ATT&CK. Attackers can use `sc.exe`, which can create, start, stop, query or delete any Windows service.

### Registry Run Keys and Startup Folder

Another method is adding an entry for the malicious payload to the registry "run keys" or the Startup Folder. The payload then runs automatically when the system starts or the user logs in.

### Timestomping

[Timestomping](https://attack.mitre.org/techniques/T1070/006/) helps the attacker avoid detection by forensic investigators and makes the malware appear to be part of a legitimate program. It modifies a file's timestamps, including modify, access, create and change times.

## Key Takeaways

- Installation gives the attacker persistent, hidden access.
- Services, run keys and the Startup Folder are common persistence locations on Windows.
- Timestomping hides malware by making its timestamps look legitimate.
