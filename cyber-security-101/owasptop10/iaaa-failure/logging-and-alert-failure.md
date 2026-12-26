# Logging and Alerting Failures

## Overview

Logging and alerting failures happen when applications do not record or alert on security-relevant events. Without these records, defenders cannot detect or investigate attacks.

Good logging supports **accountability**. Accountability means being able to prove who did what, when, and from where.

## Key Concepts

In practice, these failures look like:

- Missing authentication events in the logs.
- Vague error logs that do not explain what happened.
- No alerting on brute-force attempts or privilege changes.
- Short log retention, so evidence is deleted too soon.
- Logs stored where attackers can tamper with them.

## Key Takeaways

- Security-relevant events must be recorded and alerted on.
- Logs should show who did what, when, and from where.
- Brute-force attempts and privilege changes should trigger alerts.
- Logs need enough retention and protection from tampering to be useful in an investigation.
