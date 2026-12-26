# Kibana Discover Tab

## Objective

Learn the parts of the Kibana Discover tab and use it to search and filter VPN connection logs.

## Tools Used

- Kibana Discover
- `vpn_connections` index

## Key Concepts

The Discover tab is the main workspace in Kibana for exploring, searching and analysing raw data. Its main parts are:

- **Logs:** Each row shows a single log with the event information and its fields and values.
- **Fields pane:** The left panel lists the fields parsed from the logs. Click a field to add it to the filter or remove it from the search.
- **Index pattern:** Each type of log is stored in a different index pattern. Select the index pattern that holds the logs you need, for example the VPN logs.
- **Search bar:** Add search queries and apply filters here to narrow down the results.
- **Time filter:** Narrow results to a specific time duration.
- **Time interval chart:** Shows event counts over time.
- **Top bar:** Contains options to save the search, open saved searches, and share the search.
- **Add filter:** Apply filters to specific fields instead of typing full queries.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828133116.png)
*Figure: Kibana Discover tab with the vpn_connections index, fields pane, time chart and logs.*

## What I Did

1. Selected the `vpn_connections` index and filtered from 31 December 2021 to 2 February 2022.
2. Checked the top values of `Source_ip` and `UserName`.
3. Filtered by a single user and checked the top source IPs.
4. Investigated the spike in the time chart on 11 January.
5. Counted connections from one IP while excluding one state.
6. Created a table with selected fields.

## Findings

The `vpn_connections` index returned **2,861 hits** for the selected period.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828133809.png)
*Figure: Discover search on vpn_connections returning 2,861 hits.*

The IP address with the maximum number of connections was **238.163.231.224**, at 3.2% of the top values.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828140017.png)
*Figure: Top 5 Source_ip values. 238.163.231.224 is first with 3.2%.*

The user responsible for the overall maximum traffic was **James**, at 4.0%.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828140056.png)
*Figure: Top 5 UserName values. James is first with 4.0%.*

After filtering `UserName: "Emanda"`, there were 56 hits. The source IP with the maximum hits was **107.14.1.247** at 53.6%, followed by 107.14.4.82 at 46.4%.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828140207.png)
*Figure: Emanda filter with 56 hits. Top source IP is 107.14.1.247 at 53.6%.*

On 11 January, the spike in the time chart was caused by IP **172.201.60.191**. It made up 98.2% of the 280 hits in that period.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828140348.png)
*Figure: 11 January spike. IP 172.201.60.191 accounts for 98.2% of 280 hits.*

To count connections from IP `238.163.231.224` excluding the New York state, I edited the filter so `source_state` is not New York.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828140626.png)
*Figure: Editing the filter to exclude source_state New York.*

The result was **48 hits** from `238.163.231.224` outside New York.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828140652.png)
*Figure: Search for 238.163.231.224 excluding New York returns 48 hits.*

Finally, I created a table with the fields `Source_ip`, `UserName` and `Source_Country` and saved it. The selected fields appear as columns in the log table.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828141105.png)
*Figure: Log table with Source_ip, Source_Country and UserName as selected fields.*

## What I Learned

- The fields pane top values quickly show the busiest IPs and users.
- A spike in the time chart can be traced to a single IP with one filter.
- Filters can include or exclude values, such as excluding one state.

## Conclusion

The Discover tab makes raw VPN logs searchable. With index selection, time filters and field filters, I found the busiest IP and user, traced a traffic spike to one IP, and built a clean field table.
