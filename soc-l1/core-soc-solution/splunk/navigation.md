# Splunk Navigation and Basic Searches

## Objective

Learn the Splunk home screen and run basic searches on VPN logs to answer questions about users, IPs and countries.

## Tools Used

- Splunk Enterprise
- Search & Reporting App
- VPN logs (`VPNlogs.json`)

## Key Concepts

### Home Screen

The home screen has an **Apps Panel** and an **Explore Splunk** section. The Apps Panel shows the apps installed for the Splunk instance. The default app for every Splunk installation is **Search & Reporting**. Explore Splunk contains quick links to add data, add new Splunk apps, and access the Splunk documentation.

![](../../../cyber-security-101/assets/Pasted%20image%2020260827205106.png)
*Figure: Splunk home screen with the Apps Panel and Explore Splunk section.*

The top Splunk bar gives access to Messages, Settings, Activity, Help and Find.

![](../../../cyber-security-101/assets/Pasted%20image%2020260827205134.png)
*Figure: The top Splunk bar with Messages, Settings, Activity, Help and Find.*

### Data Sources

Splunk can take data from many sources, including files and directories, network events, IT operations, cloud services, database services, security services, virtualisation services, application servers and Windows sources.

![](../../../cyber-security-101/assets/Pasted%20image%2020260827212731.png)
*Figure: Table of Splunk data sources and their descriptions.*

### Uploading Data

Uploading data successfully takes five steps:

1. **Select Source:** Choose the log file and the data source.
2. **Select Source Type:** Select what type of logs are being ingested, for example JSON or syslog.
3. **Input Settings:** Select the index where the logs will be stored and the hostname to associate with the logs.
4. **Review:** Review all the configurations.
5. **Done:** Complete the upload. The data is uploaded and ready to be analysed.

## What I Did

1. Searched the VPN logs with the base search for `VPNlogs.json`.
2. Filtered events by username, source IP and source country.

The base search `source="VPNlogs.json" host="VPN_logs" index="vpn_logs" sourcetype="_json"` returned 2,862 events.

![](../../../cyber-security-101/assets/Pasted%20image%2020260827213255.png)
*Figure: Base Splunk search on VPN logs returning 2,862 events.*

## Findings

Filtering with `UserName="maleena"` showed **60 events** captured for the user Maleena.

![](../../../cyber-security-101/assets/Pasted%20image%2020260827213648.png)
*Figure: Search for UserName Maleena returns 60 events.*

Searching `Source_ip="107.14.182.38"` returned 26 events.

![](../../../cyber-security-101/assets/Pasted%20image%2020260827214012.png)
*Figure: Search for Source_ip 107.14.182.38 returns 26 events.*

Opening one event showed the username associated with IP 107.14.182.38 was **Smith**, with source country United States and source state Tennessee.

![](../../../cyber-security-101/assets/Pasted%20image%2020260827214027.png)
*Figure: Event details for 107.14.182.38 showing UserName Smith.*

The number of events from all countries except France, using `Source_Country!="France"`, was **2,814 events**.

![](../../../cyber-security-101/assets/Pasted%20image%2020260827214240.png)
*Figure: Search excluding France returns 2,814 events.*

The number of VPN events associated with IP 107.3.206.58 was **14 events**.

![](../../../cyber-security-101/assets/Pasted%20image%2020260827214434.png)
*Figure: Search for Source_ip 107.3.206.58 returns 14 events.*

## What I Learned

- Splunk searches start from source, host, index and sourcetype, then add field filters.
- Adding one field filter at a time quickly answers questions about a user, an IP or a country.
- Opening a single event shows all its fields, which links an IP to a username.

## Conclusion

With basic SPL field filters, I counted events for a user, linked an IP to its username, excluded a country, and counted events for a specific IP.
