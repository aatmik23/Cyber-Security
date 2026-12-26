# SIEM Dashboard and IP Hunter Practical

## Objective

Inspect the SIEM dashboard, copy the malicious IP from the critical alerts, and check it in the IP Hunter tab.

## Tools Used

- SIEM Dashboard
- IP Hunter

## What I Did

1. Opened the SIEM dashboard and reviewed the alerts.
2. Identified the critical alerts and copied the malicious IP address.
3. Switched to the IP Hunter tab and looked up the IP.

## Findings

The dashboard showed two critical alerts for the same IP: a successful SSH login from the suspicious IP address **221.181.185.159**, and unauthorized login attempts from the same IP to port 22. There was also a low alert about a user logging in after 3 failed attempts.

![](../../cyber-security-101/assets/Pasted%20image%2020260823235943.png)
*Figure: SIEM dashboard with critical SSH alerts from 221.181.185.159.*

IP Hunter found 221.181.185.159 in its database as **malicious, involved in 4 cyber attacks**. The ISP was China Mobile Communications Corporation, the domain was `chinamobile.thm`, the country was China, and the categories were Port Scan, C2 Server and PlugX.

![](../../cyber-security-101/assets/Pasted%20image%2020260824000020.png)
*Figure: IP Hunter result. 221.181.185.159 is malicious and involved in 4 cyber attacks.*

## What I Learned

- Critical alerts from the same IP should be investigated together.
- Threat intelligence lookup quickly confirms whether an IP is known malicious and what it is used for.

## Conclusion

The critical SSH alerts came from 221.181.185.159, which IP Hunter confirmed as malicious. This is a true positive that needs escalation and blocking.
