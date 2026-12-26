# SOC Workbook, Lookups and Inventory

## Objective

Use identity and asset inventory lookups to add context to alerts, and follow a workbook to triage an unusual login alert.

## Tools Used

- Identity inventory
- Asset inventory (asset lookup)
- SOC workbook

## Key Concepts

### Identity Inventory

The identity inventory lists people with their username, email, role, location and access. For example, Gregory Baker (G.Baker) is Chief Financial Officer with VPN, HQ and FINANCE access, and Raymond Lund (R.Lund) is the US Financial Adviser with VPN and FINANCE access. It also includes service accounts, such as backup and web app service accounts.

![](../../../cyber-security-101/assets/Pasted%20image%2020260825215943.png)
*Figure: Example of identities with role, location and access, including G.Baker and R.Lund.*

Identity data can come from several solutions:

| Solution | Examples | Description |
| --- | --- | --- |
| Active Directory | On-prem AD, Entra ID | AD itself is an identity database and is commonly used by SOC. |
| SSO Providers | Okta, Google Workspace | Cloud alternative for AD, an easy way to manage and search users. |
| HR Systems | BambooHR, SAP, HiBob | Limited to employees only, but usually provides full employee data. |
| Custom Solution | CSV or Excel Sheets | It is common for IT or security teams to maintain their own solutions. |

![](../../../cyber-security-101/assets/Pasted%20image%2020260825220039.png)
*Figure: Identity data solutions: Active Directory, SSO providers, HR systems and custom solutions.*

### Asset Inventory

The asset inventory, also called asset lookup, lists hosts with location, IP address, OS, owner and purpose. For example, HQ-FINFS-02 is in the UK datacentre, runs Windows Server 2022, is owned by Central IT, and is the file server for financial records.

![](../../../cyber-security-101/assets/Pasted%20image%2020260825220204.png)
*Figure: Asset inventory with hostname, location, IP, OS, owner and purpose.*

### Workbook

A workbook is a step-by-step guide for triaging one alert type. The unusual login workbook has three stages: enrichment, investigation and escalation.

## What I Did

1. Used the identity and asset lookups to judge a file-sharing alert.
2. Followed a network scanning scenario using the network diagram.
3. Reviewed the workbook stages for an unusual login alert.

## Findings

**Alert:** G.Baker logged into the HQ-FINFS-02 server, downloaded the "Financial Report US 2024.xlsx" file, and shared it with R.Lund.

With the lookups, this is a false positive. G.Baker is the Chief Financial Officer, HQ-FINFS-02 is the finance records file server, and R.Lund is the US Financial Adviser. The people, the server and the file all match their roles.

**Network scenario:**

- **08:00:** IP **103.61.240.174** repeatedly connects to a corporate firewall via port **TCP/10443**.
- **08:23:** Firewall logs show the IP was translated to the internal IP **10.10.0.53**.
- **08:25:** IP 10.10.0.53 scans the **172.16.15.0/24** network range but does not find open ports.
- **08:32:** The same IP scans the **172.16.23.0/24** network range, and the attack seems to be ongoing.

The network diagram shows why this matters. The threat actor at 103.61.240.174 reaches the firewall through the exposed VPN port 10443. Behind the firewall are the database subnet 172.16.15.0/24, the VPN subnet 10.10.0.0/16 and the office subnet 172.16.23.0/24, which are exactly the ranges being scanned.

![](../../../cyber-security-101/assets/Pasted%20image%2020260825221532.png)
*Figure: Network diagram showing the threat actor, firewall, exposed ports and internal subnets.*

The workbook flow starts with enrichment: receive the alert, use BambooHR to find the user's expected location, look up the login IP in threat intelligence and anonymisation detection services. Then investigation: if the login IP is confirmed malicious, escalate. Otherwise use Splunk to list user actions after the login, check for suspicious actions such as an MFA reset, and run the Login Timeline dashboard. Finally, escalation: contact the user if needed, write the alert report and escalate to the L2 analyst, or close the alert as a false positive.

![](../../../cyber-security-101/assets/Pasted%20image%2020260825221755.png)
*Figure: Workbook flowchart with enrichment, investigation and escalation stages.*

The three workbook stages in short:

1. **Enrichment:** Use threat intelligence and identity inventory to get information about the affected user.
2. **Investigation:** Using the gathered data and SIEM logs, make your verdict on whether the login is expected.
3. **Escalation:** Escalate the alert to L2 or communicate the login with the user if necessary.

![](../../../cyber-security-101/assets/Pasted%20image%2020260825221858.png)
*Figure: Workbook stages: enrichment, investigation and escalation.*

## What I Learned

- Lookups add context. The same file share looks malicious or normal depending on who did it and on which server.
- A network diagram explains scan targets: database, VPN and office subnets behind the firewall.
- A workbook turns triage into repeatable steps: enrich, investigate, then escalate or close.

## Conclusion

Identity and asset inventory prevented a false escalation in the finance file case, and the workbook gives a clear path for unusual login alerts.
