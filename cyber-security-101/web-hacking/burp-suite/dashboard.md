# Burp Suite Dashboard

## Overview

The Dashboard is the first screen in Burp Suite. It shows background tasks, the event log, issue activity and advisories in one place.

![](../../assets/Pasted%20image%2020260819193156.png)
*Figure: The Burp Dashboard, with Tasks, Event log, Issue activity and Advisory panels.*

## Key Concepts

- **Tasks:** This panel defines background tasks that Burp runs while the application is in use. The default "Live passive crawl" task logs the pages visited and is enough for this module. Burp Suite Professional adds features such as on-demand scans.
- **Event log:** This panel records actions performed by Burp Suite, such as starting the proxy service, and details of connections made through Burp.
- **Issue activity:** This is a Burp Suite Professional feature. It shows vulnerabilities found by the automated scanner, ranked by severity and filterable by certainty.
- **Advisory:** This panel gives detailed information about a selected vulnerability, including references and suggested fixes.

## Key Takeaways

- Tasks show what Burp is doing in the background.
- The Event log is the first place to check when something does not start or connect.
- Issue activity and Advisory belong to the Professional scanner workflow.
