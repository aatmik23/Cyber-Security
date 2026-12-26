# Alert Process: Creating Detection Rules

## Overview

Detection rules turn log activity into alerts. This note gives two use cases based on Windows Event IDs.

## Key Concepts

### Use Case 1: Event Log Cleared

Adversaries tend to remove the logs during the post-exploitation phase to remove their tracks. A unique Event ID, **104**, is logged every time a user tries to remove or clear event logs. To create a rule based on this activity, the condition can be set as follows:

> **Rule:** If the log source is WinEventLog **AND** EventID is **104**, trigger an alert: `Event Log Cleared`.

### Use Case 2: whoami Command Execution

An attacker may run the `whoami` command. A rule can detect this activity:

> **Rule:** If the log source is WinEventLog **AND** EventCode is **4688**, and NewProcessName contains **whoami**, then trigger an alert: `WHOAMI command Execution DETECTED`.

## Practical Steps

1. Identify the suspicious activity, such as clearing event logs or running `whoami`.
2. Find the log source and the Event ID or EventCode for that activity.
3. Write the rule condition using AND, with extra fields such as NewProcessName where needed.
4. Set the alert name that will trigger when the condition matches.

## Key Takeaways

- Event ID 104 is logged when event logs are cleared.
- EventCode 4688 with NewProcessName containing `whoami` detects whoami execution.
- A rule combines a log source, an event code, and a condition to trigger an alert.
