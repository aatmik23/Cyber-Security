# Creating Visualizations in Kibana

## Objective

Create visualizations in Kibana from the `vpn_connections` data. Show correlation between fields and build a table of failed VPN connection attempts.

## Tools Used

- Kibana Visualize Library
- `vpn_connections` data view

## What I Did

1. Used the correlation option to relate two fields in one visualization.
2. Created a failed connection attempts table with a filter for failed events.
3. Checked which user had the greatest number of failed attempts.

## Findings

### Correlation Option

Often, we need to create correlations between multiple fields. Dragging the required field into the middle creates a correlation in the visualization. Here, `Source_Country` was selected as the second field to show correlation with the client `Source_IP`. The result is a pie chart for the top 5 `Source_Country` values.

![Pie-chart for TOP 5 Source_Country](https://cdn-images.tryhackme.com/user-uploads/5e8dd9a4a45e18443162feab/room-content/e5f27f38815a495499935f5a373728a6.png)
*Figure: Pie chart showing the top 5 Source_Country values.*

### Failed Connection Attempts Visualization

For the failed connection visualization, use the `vpn_connections` data view. Set the time picker to include January 2022, then filter for `action: failed`. Do not exclude failed events; the table should only show failed VPN connection attempts. Use `UserName` and `Source_ip` as the table fields.

![Showing how to create a visualization for failed Attempts](https://cdn-images.tryhackme.com/user-uploads/5e8dd9a4a45e18443162feab/room-content/93e9aebb89efb58df9ab5a52eeb0177c.gif)
*Figure: Creating a table visualization for failed VPN connection attempts.*

The table showed the IP `172.201.60.191` with 274 failed attempts.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828150547.png)
*Figure: Failed attempts table. IP 172.201.60.191 has 274 failed attempts.*

Adding the username field showed that the user with the greatest number of failed attempts was **Simon**, from IP `172.201.60.191`, with 274 failed attempts.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828151303.png)
*Figure: Failed attempts by IP and username. Simon has the most, with 274 attempts.*

## What I Learned

- Dragging a second field into a visualization creates a correlation between fields.
- A simple filter such as `action: failed` turns raw VPN logs into a clear failed-attempts table.
- One IP and one user standing out with 274 failed attempts is a strong sign to investigate further.

## Conclusion

Kibana visualizations make patterns in VPN logs easy to see. The failed attempts table clearly showed Simon from `172.201.60.191` as the top source of failed connections.
