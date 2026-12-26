# System Attack Vectors

## Overview

System attack vectors target software and configuration instead of people. The main examples here are supply chain attacks, vulnerabilities and misconfigurations, and how to respond to each.

## Key Concepts

### Supply Chain Attacks

Your PC is home to hundreds of apps, including web browsers, messengers, development and entertainment software. Every app depends on thousands of libraries. If threat actors breach one app or library and push an update to all its users, all of them will be compromised. This technique is called a supply chain attack. Famous examples are the [SolarWinds](https://attack.mitre.org/campaigns/C0024/#:~:text=Victims%20of%20this%20campaign%20included%20government) and [3CX](https://cloud.google.com/blog/topics/threat-intelligence/3cx-software-supply-chain-compromise) breaches, which affected thousands of companies.

### Responding to Vulnerabilities

The answer to a CVE is always a **patch**: an update supplied by the software vendor. Even for zero-days, you must wait for a patch, vigilantly monitor for exploitation traces, and survive the stressful period before the patch is released. For example, by:

- Restricting access to the system to trusted IPs only
- Applying temporary measures provided by the vendor
- Blocking known attack patterns on the IPS or WAF

### Misconfigurations

Misconfigurations do not require a software update, just a better setup. As an analyst, you will often spot them only after threat actors exploit them. In smaller companies, you might also be responsible for a more proactive response, for example:

- **Penetration testing:** Hire ethical hackers who simulate an attack and report discovered security flaws.
- **Vulnerability scans:** Periodically run tools that can detect default passwords or outdated software.
- **Configuration audits:** Manually review systems against best practices, such as [CIS benchmarks](https://www.cisecurity.org/cis-benchmarks).

### Mitigations

| Mitigation | Description |
| --- | --- |
| Patch Management | A process of tracking and patching vulnerable systems significantly reduces the chance of a successful attack. |
| Training for IT | If IT knows the risks of misconfigurations, they are less likely to leave systems unprotected. |
| Network Protection | The system is much harder to breach if access is restricted to trusted people or IP addresses. |
| Antivirus Protection | As with attacks on humans, a good antivirus can stop or at least detect many attacks. |

## Key Takeaways

- Supply chain attacks compromise many users through one trusted update.
- Vulnerabilities are fixed with patches. Until then, restrict access and block attack patterns.
- Misconfigurations are fixed with better setup, found through testing, scanning and audits.
