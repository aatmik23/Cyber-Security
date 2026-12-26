# Dissecting CAPA Results (Part 2): Malware Behavior Catalogue (MBC)

## Overview

This note explains the MBC block of a CAPA result. MBC describes what the malware does. It groups each behaviour under an objective and gives it an identifier.

## Key Concepts

### Malware Behavior Catalogue (MBC)

**MBC** in malware analysis usually means **Malware Behavior Catalog**. It is a framework used to describe **what malware does**, rather than only identifying the malware family.

For example, MBC can describe behaviours such as:

- **Process injection** — malware injects code into another process.
- **File deletion** — malware deletes files.
- **Command execution** — malware executes commands.
- **Credential theft** — malware attempts to obtain credentials.
- **Network communication** — malware communicates with another system.
- **Persistence** — malware tries to remain active after a reboot.

For the sample file, CAPA reported MBC objectives and behaviours such as anti-behavioral analysis, anti-static analysis, HTTP communication, Base64 and XOR encoding, file creation and deletion, memory allocation, and process creation.

![MBC format examples](../../assets/Pasted%20image%2020260812135043.png)

*Figure: The two MBC formats. One is Objective::Behavior::Method [Identifier]. The other is Objective::Behavior::[Identifier].*

### Objectives

The objectives are based on **ATT&CK tactics in the context of malware behaviour**.

| Objective | Explanation |
| --- | --- |
| **Anti-Behavioral Analysis** | Malware attempts to avoid detection by hindering behavioural analysis using tools such as sandboxes or debuggers. |
| **Anti-Static Analysis** | Malware attempts to obstruct or add complexity to static analysis. This makes it harder for security professionals to identify and understand its malicious behaviours and intentions. |
| **Collection** | Malware focuses on identifying and gathering information from the targeted machine or network. |
| **Command and Control** | Malware establishes communication with compromised systems, for example through command and control servers or peer-to-peer networks. This allows attackers to execute commands, exfiltrate data, or carry out other malicious activities. |
| **Credential Access** | The primary aim of the malware is to steal account credentials, such as usernames and passwords. |
| **Defense Evasion** | The malware aims to bypass the detection and security mechanisms present within the system. |
| **Discovery** | Malware seeks to collect detailed information about the configuration and setup of the system or network environment, including hardware, software, and network infrastructure. |
| **Execution** | Malware is designed to execute unauthorised commands or code on a targeted computer system without the user's consent. This can include stealing personal information, damaging files, or gaining unauthorised access. |
| **Exfiltration** | Malware infiltrates computer systems or networks to steal and extract sensitive data. This can include personal information and financial details. |
| **Impact** | Malware aims to manipulate, disrupt, or damage computer systems and data. It can enter computers through infected emails or compromised websites, leading to financial loss, privacy breaches, and system instability. |
| **Lateral Movement** | Malware seeks to spread through the network, either actively through machine access or passively, such as via malicious emails. |
| **Persistence** | Malware is designed to remain undetected and operational on a computer system for an extended period. |
| **Privilege Escalation** | Malware seeks to infiltrate a computer system or network to gain elevated permissions or control. |

### Micro-Objectives

Micro-objectives group smaller behaviours. Examples from the notes are:

| Micro-Objective | Description |
| --- | --- |
| **Process** | Behaviours related to processes, such as creating a process, setting thread context, terminating a process, and checking a mutex. |
| **Memory** | Behaviours such as allocating memory, changing memory protection, and freeing memory. |
| **Communication** | Behaviours such as DNS, FTP, ICMP, and SMTP network traffic. |
| **Data** | Behaviours such as checking strings, compressing data, decoding data, and encoding data. |

![MBC micro-objectives and micro-behaviours](../../assets/Pasted%20image%2020260812150658.png)

*Figure: Micro-objectives with their micro-behaviours and identifiers, such as Allocate Memory [C0007], Create Process [C0017], HTTP Communication [C0002], and Check String [C0019].*

### MBC Behaviour and Method

A behaviour can also have a method. The method gives more detail about how the behaviour is done.

![MBC behaviours, methods, and identifiers](../../assets/Pasted%20image%2020260812150819.png)

*Figure: Behaviours with their methods and identifiers, such as Argument Obfuscation [B0032.020], Stack Strings [B0032.017], Read Header [C0002.014], Base64 [C0026.001], and XOR [C0026.002].*

## Key Takeaways

- MBC describes malware behaviour, not only the malware family.
- Each entry has an objective, a behaviour, and an identifier. Some entries also have a method.
- Micro-objectives such as Process, Memory, Communication, and Data group smaller behaviours.
