# Dissecting CAPA Results (Part 1): General Information, MITRE ATT&CK, and MAEC

## Overview

This note explains the first blocks of a CAPA result. These blocks give general information about the file. They also map its behaviour to MITRE ATT&CK and MAEC.

## Key Concepts

### General Information

The first block contains basic information about the file.

- The cryptographic hashes, such as `md5` and `sha1`/`sha256`, identify the file.
- The `analysis` field tells us how CAPA performed its analysis on the file.
- The `os` field reveals the operating system context for which the identified capabilities apply.
- The `arch` field allows us to determine whether we are dealing with a binary related to x86 architecture.
- The `path` field shows where the analysed file was located.

```text
┌─────────────┬────────────────────────────────────────────────────────────────────────────────────┐
│ md5         │ 3b9d26d2e7433749f2c32edb13a2b0a2                                                   │
│ sha1        │ 969437df8f4ad08542ce8fc9831fc49a7765b7c5                                           │
│ sha256      │ ae7bc6b6f6ecb206a7b957e4bb86e0d11845c5b2d9f7a00a482bef63b567ce4c                   │
│ analysis    │ static                                                                             │
│ os          │ windows                                                                            │
│ format      │ pe                                                                                 │
│ arch        │ i386                                                                               │
│ path        │ /home/strategos/Room-CAPA/cryptbot.bin                                             │
└─────────────┴────────────────────────────────────────────────────────────────────────────────────┘
```

### MITRE ATT&CK

MITRE ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge) is a global knowledge base. It documents the tactics and techniques used by threat actors at every stage of a cyber attack. This includes gaining initial access, maintaining a presence, escalating privileges, evading defences, and moving laterally within a network.

CAPA writes each mapping in a fixed format:

| Format | Sample | Explanation |
| --- | --- | --- |
| **ATT&CK Tactic**::**ATT&CK Technique**::**Technique Identifier** | Defense Evasion::Obfuscated Files or Information::T1027 | **Defense Evasion** is the tactic. **Obfuscated Files or Information** is the technique. **T1027** is the technique identifier. |
| **ATT&CK Tactic**::**ATT&CK Technique**::**ATT&CK Sub-Technique**::**Technique Identifier**[.]**Sub-Technique Identifier** | Defense Evasion::Obfuscated Files or Information::Indicator Removal from Tools T1027.005 | **Defense Evasion** is the tactic. **Obfuscated Files or Information** is the technique. **Indicator Removal from Tools** is the sub-technique. **T1027** is the technique identifier. **005** is the sub-technique identifier. |

For the sample file, CAPA reported these tactics and techniques:

```text
┌──────────────────────┬───────────────────────────────────────────────────────────────────────────┐
│ ATT&CK Tactic        │ ATT&CK Technique                                                          │
├──────────────────────┼───────────────────────────────────────────────────────────────────────────┤
│ DEFENSE EVASION      │ Obfuscated Files or Information [T1027]                                   │
│                      │ Obfuscated Files or Information::Indicator Removal from Tools [T1027.005] │
│                      │ Virtualization/Sandbox Evasion::System Checks [T1497.001]                 │
│ DISCOVERY            │ File and Directory Discovery [T1083]                                      │
│ EXECUTION            │ Command and Scripting Interpreter::PowerShell [T1059.001]                 │
│                      │ Shared Modules [T1129]                                                    │
│ IMPACT               │ Resource Hijacking [T1496]                                                │
│ PERSISTENCE          │ Scheduled Task/Job::At [T1053.002]                                        │
│                      │ Scheduled Task/Job::Scheduled Task [T1053.005]                            │
└──────────────────────┴───────────────────────────────────────────────────────────────────────────┘
```

### MAEC

MAEC stands for **Malware Attribute Enumeration and Characterization**. It is a standardised language and framework for describing malware and its characteristics.

In cybersecurity, MAEC is used to describe:

- **Malware behaviours** — what the malware does.
- **Capabilities** — for example, keylogging, file deletion, or credential theft.
- **Artifacts** — files, registry keys, mutexes, and similar items.
- **Relationships** — how different malware components or behaviours are connected.
- **Indicators** associated with the malware.

Two MAEC values from the notes are:

| MAEC Value | Description |
| --- | --- |
| Launcher | Exhibits behaviours that trigger specific actions similar to malware behaviour. |
| Downloader | Exhibits behaviours in which it downloads and executes other files. This is usually seen in more complex malware. |

![Downloader behaviours listed in the course material](../../assets/Pasted%20image%2020260812132839.png)

*Figure: Behaviours linked to a downloader, including dropping additional payloads, activating persistence mechanisms, and connecting to command-and-control (C2) servers.*

When CAPA tags a file with the **Downloader** MAEC value, the file shows behaviour similar to, but not limited to:

- Fetching additional payloads or resources from the internet.
- Pulling in updates.
- Executing secondary stages.
- Retrieving configuration files.

## Key Takeaways

- The general information block identifies the file and the analysis context.
- The MITRE ATT&CK block maps behaviour to known tactics and techniques.
- The MAEC block describes the malware category, such as launcher or downloader.
- Some of these behaviours also appear in the Malware Behavior Catalogue (MBC) and the Capability block.
