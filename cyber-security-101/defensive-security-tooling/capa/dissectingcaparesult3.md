# Dissecting CAPA Results (Part 3): Capability and Namespace

## Overview

This note explains the Capability block of a CAPA result. Each capability is a rule name. Each rule belongs to a namespace. CAPA uses namespaces to group items with the same purpose.

## Key Concepts

### Capability

The Capability block lists what the file can do. For the sample, it includes referencing anti-VM strings, containing obfuscated stack strings, referencing an HTTP User-Agent string, encoding data with Base64 and XOR, creating and deleting files, creating a process, running a PowerShell expression, and scheduling tasks.

![CAPA capability and namespace output](../../assets/Pasted%20image%2020260812163638.png)

*Figure: CAPA output listing each capability next to its namespace, such as anti-analysis/anti-vm/vm-detection and persistence/scheduled-tasks.*

### Namespace Format

Each entry follows a fixed format:

`Capability (Rule Name)::TLN (Top-Level Namespace)/Namespace`

![CAPA capability and namespace format](../../assets/Pasted%20image%2020260812163818.png)

*Figure: Format example. "Reference anti-VM strings" is the capability, "Anti-Analysis" is the top-level namespace, and "anti-vm/vm-detection" is the namespace.*

### Namespaces and Rule Files

Each namespace contains rule files in YAML format. For example, the `anti-vm/vm-detection` namespace contains rules to detect lab machine (VM) environments. These rules look for strings or patterns that malware uses to detect VMs, such as VMware-specific registry keys or the presence of VMware tools.

The `obfuscation` namespace covers techniques that hide the true purpose of the code. Examples include string encryption, code obfuscation, packing, and anti-debugging tricks.

![Anti-analysis namespaces and their rule files](../../assets/Pasted%20image%2020260812164523.png)

*Figure: The Anti-Analysis top-level namespace, its anti-vm/vm-detection and obfuscation namespaces, and example rule YAML files.*

### Top-Level Namespaces (TLN)

| Top-Level Namespace | What It Contains |
| --- | --- |
| anti-analysis | Rules to detect behaviours malware uses to evade analysis, such as obfuscation, packing, and anti-debugging techniques. |
| collection | Data-related rules for data that malware may enumerate and collect for exfiltration or other purposes. This is the "data-gathering" aspect of malware behaviour. |
| communication | Rules for communication behaviours, including data transmission and reception, command and control communications, and other network-related behaviours. |
| compiler | Rules and configurations for recognising specific build environments or compilers used to generate executables. |
| data-manipulation | Rules for behaviours that alter data within executable files, such as string encryption and data encoding. |

![Top-level namespaces, part 1](../../assets/Pasted%20image%2020260812165133.png)

*Figure: Top-level namespaces anti-analysis, collection, communication, compiler, and data-manipulation, with an explanation of each.*

| Top-Level Namespace | What It Contains |
| --- | --- |
| executable | Rules for attributes in executable files, such as PE sections or debug information. |
| host-interaction | Rules for behaviours involving interaction with the host system, such as reading, writing, or modifying files and directories on disk. |
| impact | Rules for the potential consequences or effects of a program's behaviour, such as remote access, data exfiltration, destruction, or modification. |
| internal | Rules for internal use within the CAPA tool, such as rule development and execution. They are not intended for direct use by analysts or for reporting. |
| lib | Building blocks used to create other rules. |
| linking | Rules to identify behaviours involving linking or dynamically loading external code or libraries during program execution. |

![Top-level namespaces, part 2](../../assets/Pasted%20image%2020260812165146.png)

*Figure: Top-level namespaces executable, host-interaction, impact, internal, lib, and linking, with an explanation of each.*

| Top-Level Namespace | What It Contains |
| --- | --- |
| load-code | Rules for behaviours associated with dynamically loading or executing code during program execution. |
| malware-family | Rules linked to particular malware families or groups. They help identify distinct characteristics or "signatures" of known malware families. |
| nursery | A staging ground that contains rules that are not quite polished. |
| persistence | Rules for behaviours associated with maintaining access or persistence within a compromised system. |
| runtime | Rules that seek to identify the language or platform on which the program runs. |
| targeting | Rules for behaviours exhibited by programs that interact with ATMs. |

![Top-level namespaces, part 3](../../assets/Pasted%20image%2020260812165200.png)

*Figure: Top-level namespaces load-code, malware-family, nursery, persistence, runtime, and targeting, with an explanation of each.*

### How the Levels Fit Together

A top-level namespace contains namespaces. Each namespace contains rule files.

![Namespace hierarchy diagram](../../assets/Pasted%20image%2020260812165210.png)

*Figure: Diagram showing a top-level namespace branching into namespaces, and each namespace containing rule YAML files.*

## Practical Steps / Commands

To read a saved CAPA result file:

```powershell
Get-Content .\cryptbot_vv.txt
```

To save a very verbose CAPA result as JSON:

```powershell
capa.bin -j -vv .\cryptbot.bin > cryptbot_vv.json
```

## Key Takeaways

- A capability is the rule name. It states what the file can do.
- The namespace groups rules with the same purpose.
- The top-level namespace is the broadest group. Rule YAML files sit inside each namespace.
