# EDR Detection and Response Capabilities

## Overview

EDR does not rely on one detection method. It combines behaviour, anomalies, threat intelligence, ATT&CK mapping and machine learning. After detection, it also gives the analyst several response options.

## Key Concepts

### Detection

#### Behavioural Detection

Instead of only matching signatures of known threats, EDR observes the complete behaviour of a file. Advanced malware is crafted to look clean and uses legitimate processes to carry out the attack. EDR catches this behaviour.

**Example:** `winword.exe` spawning an `.exe` file is flagged. A Word document spawning PowerShell is an unusual parent-child relationship.

#### Anomaly Detection

Over time, EDR learns the baseline behaviour of each endpoint. Activity that deviates from this baseline is flagged. Malicious activity usually makes the endpoint behave differently from normal, so EDR picks it up. This can sometimes create false positives, but the full context helps the analyst judge whether the activity is legitimate.

**Example:** A process modifies an auto-start registry key. This is not common behaviour on that endpoint, so it is flagged.

#### Threat Intelligence Matching

EDR products integrate with threat intelligence feeds. Except for zero-day attacks, most attacks have indicators published in these feeds. EDR flags any activity that matches a known indicator of compromise (IOC).

**Example:** A user downloads a file that drops an executable. The hash of that executable matches the threat intelligence feed, so EDR flags it immediately.

#### ATT&CK Mapping

Flagged activity is not only marked malicious or suspicious. It is also mapped to the MITRE ATT&CK tactic and technique, which shows the attack stage. This is very helpful for analysts.

**Example:** If EDR flags the creation of a scheduled task, it maps the activity to the technique **Scheduled Task/Job**.

#### Machine Learning Algorithms

Advanced threat actors try to evade defences, and their activity may bypass other detection techniques. Modern EDR products use machine learning models trained on large datasets of normal and malicious behaviour. The models can detect complex attack patterns.

**Example:** In some attacks, no single action is malicious by itself, but the whole chain is malicious. Fileless attacks and multi-stage intrusions are often detected this way.

### Response

Detection is followed by response. EDR offers automated and manual response. Policies can block known malicious behaviour automatically. Manual response gives a wider range of options:

- **Isolate host:** Isolate the infected endpoint from the network. Most attacks start on one endpoint and move laterally to others. Isolating the endpoint in time can stop this spread.
- **Terminate process:** Not every incident needs host isolation. Some hosts run core business operations, and isolating them could cause more loss than the malicious activity. Terminating the malicious process can be enough. This must be done carefully, because terminating a legitimate process can disrupt the endpoint.
- **Quarantine:** A malicious file can be moved to an isolated location where it cannot run. The analyst can then review it and restore or permanently remove it.
- **Remote access:** The analyst can remotely access the shell of an endpoint. This is useful when the built-in response is not enough. The analyst can get deeper visibility, run scripts, or collect data from the host. An example is the CrowdStrike Falcon Real Time Response (RTR) console.

## Key Takeaways

- EDR detection combines behaviour, anomaly, threat intelligence, ATT&CK mapping and machine learning.
- A single clean-looking action can still be part of a malicious chain.
- Response options range from terminating one process to isolating the whole host. Choose the least disruptive option that contains the threat.
