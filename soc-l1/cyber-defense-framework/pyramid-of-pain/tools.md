# Pyramid of Pain: Tools

## Objective

Understand the tools level of the Pyramid of Pain and the defender weapons that work at this level, including YARA rules and fuzzy hashing.

## Tools Used

- MalwareBazaar and Malshare
- SOC Prime Threat Detection Marketplace
- SSDeep fuzzy hashing

## Key Concepts

At this level, detection capability against the attacker's artifacts is much stronger. The attacker would most likely give up trying to break into your network, or go back and create a new tool that serves the same purpose. It can be game over for the attackers, because they would need to invest money in building a new tool, find a tool with the same potential, or get training to become proficient in a certain tool.

Attackers use utilities to create malicious macro documents (maldocs) for spearphishing attempts, a backdoor to establish C2 (Command and Control) infrastructure, custom .EXE and .DLL files, payloads, and password crackers.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828230015.png)
*Figure: Attacker utilities include maldocs, backdoors, custom executables, payloads and password crackers.*

### Defender Weapons at This Level

Antivirus signatures, detection rules and YARA rules are great weapons against attackers at this stage.

- [MalwareBazaar](https://bazaar.abuse.ch/) and [Malshare](https://malshare.com/) provide access to samples, malicious feeds and YARA results. These are helpful for threat hunting and incident response.
- For detection rules, the [Prime Threat Detection Marketplace](https://tdm.socprime.com/) is a platform where security professionals share detection rules for different threats, including the latest ones exploited in the wild.

### Fuzzy Hashing

Fuzzy hashing is also a strong weapon against the attacker's tools. It helps perform similarity analysis: matching two files with minor differences based on their fuzzy hash values. One example is [SSDeep](https://ssdeep-project.github.io/ssdeep/index.html). The SSDeep website also explains fuzzy hashing in full.

Example of SSDeep from VirusTotal:

![](https://i.ibb.co/qnyYHtR/ssdeep.png)
*Figure: SSDeep fuzzy hash example from VirusTotal.*

## Key Takeaways

- Detecting the attacker's tools causes serious pain. Rebuilding or relearning tools costs time and money.
- YARA rules, detection rules and sample repositories help defenders hunt tool usage.
- Fuzzy hashing finds similar files even when small changes alter the normal hash.
