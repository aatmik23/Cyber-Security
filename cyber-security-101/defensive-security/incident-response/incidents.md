# Incidents, Events, and Alerts

## Overview

Processes generate events. Security solutions turn some events into alerts. True positive alerts are sometimes referred to as incidents.

## Key Concepts

- There are interactive and non-interactive processes.
- Both types of processes generate several events. Anything they do, an event is logged for what they have done.

![From processes to alerts](../../assets/Pasted%20image%2020260809222037.png)

*Figure: Processes such as Explorer.exe, Lsass.exe, Svchost.exe, and Wininit.exe are watched by a security solution, which sends alerts to the security team.*

- When a security solution finds an event or a group of events associated with a possible harmful activity, it triggers an alert.
- Alerts that point to something dangerous but are not harmful are referred to as **false positives**.
- Alerts that point to something harmful and are actually dangerous are called **true positives**.
- True positive alerts are sometimes referred to as **incidents**.
- Incidents can be categorized as low, medium, high, or critical. This is based on the impact they can create.

## Key Takeaways

- Every process action can generate a logged event.
- A security solution triggers an alert for possible harmful activity.
- A false positive is not harmful. A true positive is actually dangerous.
- Incidents are rated low, medium, high, or critical by impact.
