# Tcpdump Filtering Expressions

## Overview

Filter expressions select only the packets you want, by host, by port, or by protocol. Logical operators combine filters.

## Key Concepts

### Filtering by IP

```shell-session
tcpdump host example.com -w http.pcap
```

- `src host IP` or `src host HOSTNAME` filters by source host.
- `dst host IP` or `dst host HOSTNAME` filters by destination host.

### Filtering by Port

```shell-session
user@TryHackMe$ sudo tcpdump -i ens5 port 53 -n
```

- `src port PORT_NUMBER` filters by source port.
- `dst port PORT_NUMBER` filters by destination port.

### Filtering by Protocol

Examples include `ip`, `ip6`, `udp`, `tcp`, and `icmp`.

```shell-session
sudo tcpdump -i ens5 icmp -n
```

### Logical Operators

- `and` — `tcpdump host 1.1.1.1 and tcp` captures `tcp` traffic with `host 1.1.1.1`.
- `or` — `tcpdump udp or icmp` captures UDP or ICMP traffic.
- `not` — `tcpdump not tcp` captures traffic that is not TCP.

### Summary

| Command | Explanation |
| --- | --- |
| `tcpdump host IP` or `tcpdump host HOSTNAME` | Filters packets by IP address or hostname |
| `tcpdump src host IP` | Filters packets by a specific source host |
| `tcpdump dst host IP` | Filters packets by a specific destination host |
| `tcpdump port PORT_NUMBER` | Filters packets by port number |
| `tcpdump src port PORT_NUMBER` | Filters packets by the specified source port number |
| `tcpdump dst port PORT_NUMBER` | Filters packets by the specified destination port number |
| `tcpdump PROTOCOL` | Filters packets by protocol; examples include `ip`, `ip6`, and `icmp` |

You can count the matching lines by piping the output through the `wc` command.

## Key Takeaways

- Filter by host, port, or protocol, and narrow further with `src` and `dst`.
- Combine filters with `and`, `or`, and `not`.
