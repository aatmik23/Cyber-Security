

## Correlation Option

Often, we require creating correlations between multiple fields. Dragging the required field in the middle will create a correlation tab in the visualization tab. Here, we selected the `Source_Country` as the second field to show a correlation among the client `Source_IP`.

![Pie-chart for TOP 5 Source_Country](https://cdn-images.tryhackme.com/user-uploads/5e8dd9a4a45e18443162feab/room-content/e5f27f38815a495499935f5a373728a6.png)


## Failed Connection Attempts Visualization

**Failed attempts filter:** For the failed connection visualisation, use the `vpn_connections` data view, set the time picker to include January 2022, then filter for `action: failed`. Do not exclude failed events; the table should only show failed VPN connection attempts. Use `UserName` and `Source_ip` as the table fields.

We'll use the knowledge gained above to create a table to show the user and the IP address involved in failed attempts.

![Showing how to create a visualization for failed Attempts](https://cdn-images.tryhackme.com/user-uploads/5e8dd9a4a45e18443162feab/room-content/93e9aebb89efb58df9ab5a52eeb0177c.gif)




![](../../../cyber-security-101/assets/Pasted%20image%2020260828150547.png)

Which user was observed with the greatest number of failed attempts?

![](../../../cyber-security-101/assets/Pasted%20image%2020260828151303.png)