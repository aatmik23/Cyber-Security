# KQL Overview: Searching with Queries

## Objective

Use KQL search queries in Kibana Discover to filter VPN logs by country, user and time.

## Tools Used

- Kibana Discover with KQL
- `vpn_connections` index

## What I Did

1. Created a query for logs where `Source_Country` is the United States and the user is James or Albert.
2. Created a query for a terminated user to check for VPN connections after termination.

## Findings

The query `Source_Country : "United States" and UserName : "James" or "Albert"` returned **161 hits**.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828145631.png)
*Figure: KQL query for United States logs from James or Albert returns 161 hits.*

User **Johny Brown** was terminated on 1 January 2022. Searching `UserName : "Johny Brown"` after that date returned **1 hit**, on 7 January 2022. This means a VPN connection was still observed after his termination, which needs investigation.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828145835.png)
*Figure: KQL query for Johny Brown returns 1 hit after his termination date.*

## What I Learned

- KQL queries filter logs by field and value, and can combine conditions with `and` and `or`.
- Searching a terminated user is a simple check for account misuse after termination.

## Conclusion

KQL makes targeted log searches fast. The country and user query returned 161 records, and the terminated-user check found one VPN connection that should not have happened.
