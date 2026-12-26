# Log Sources and Log Ingestion

## Overview

Logs come from Windows machines, Linux machines, and web servers. They are then ingested into a centralized SIEM for continuous monitoring.

## Key Concepts

### Windows Machine

Windows records every event. Events can be viewed through the Event Viewer. Windows assigns a unique ID to each type of log activity. This makes it easy for the analyst to examine and keep track of events. To view events in a Windows environment, type `Event Viewer` in the search bar.

### Linux Machine

Linux OS stores all the related logs, such as events, errors, and warnings. These are then ingested into the SIEM for continuous monitoring. Some common locations where Linux stores logs are:

- `/var/log/httpd` — contains HTTP request/response and error logs.
- `/var/log/cron` — events related to cron jobs are stored in this location.
- `/var/log/auth.log` and `/var/log/secure` — store authentication-related logs.
- `/var/log/kern` — stores kernel-related events.

### Web Server

It is important to monitor all requests and responses coming in and out of the web server for any potential web attack attempt. Common locations to write all Apache-related logs are `/var/log/apache` or `/var/log/httpd`.

![Log sources sending logs to a SIEM](../../assets/Pasted%20image%2020260810012349.png)

*Figure: Windows, Linux, web server, and other systems sending their logs into a central SIEM.*

### Log Ingestion

Log ingestion means collecting logs and sending them to a centralized SIEM.

- **Agent/Forwarder:** Software installed on endpoints that sends logs to the SIEM.
- **Syslog:** A protocol used to send logs from servers and devices to a central system.
- **Manual upload:** Offline log files are uploaded for analysis.
- **Port forwarding:** Devices send logs to a specific listening port on the SIEM.

## Key Takeaways

- Windows events are viewed in Event Viewer, each with a unique ID.
- Linux logs are stored in locations such as `/var/log/auth.log` and `/var/log/kern`.
- Web server logs help monitor for web attack attempts.
- Logs reach the SIEM by agent/forwarder, syslog, manual upload, or port forwarding.
