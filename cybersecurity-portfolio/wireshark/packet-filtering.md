# Packet Filtering in Wireshark

| Item | Details |
| --- | --- |
| Lab | Packet filtering |
| Tools | Wireshark display filters |
| Skills demonstrated | Applying and preparing display filters, conversation filters, adding columns, following a stream, filtering by protocol, port, and IP address, combining filters |

## Overview

Display filters show only the packets you care about. You can filter with the right-click menu, or with **Analyze → Apply as Filter**.

## Key Concepts

### Conversation Filter

The Conversation Filter focuses on IP addresses and port numbers. It shows the traffic between two endpoints.

### Prepare as Filter

**Prepare as Filter** lets you build a display filter without applying it immediately. This is useful when you are creating a complex filter step by step.

### Apply as Column

**Apply as Column** adds the selected field as a new column in the packet list. You can then see that information for every packet without opening each one.

### Follow Stream

Follow Stream shows the full conversation between two endpoints in order. For HTTP, it shows the request and the response together as readable text.

![Follow HTTP Stream window showing a GET request and a 200 OK response](../../cyber-security-101/assets/Pasted%20image%2020260804183707.png)

*Figure: Follow HTTP Stream (`tcp.stream eq 0`) from `Exercise.pcapng`. The request is `GET /download.html HTTP/1.1` to `www.ethereal.com` with a Mozilla/5.0 user agent. The response is `HTTP/1.1 200 OK` from an Apache server, with `Content-Length: 18070` and an `ETag` header.*

### Common Protocol Filters

| Filter | Shows |
| --- | --- |
| `http` | HTTP traffic |
| `https` | HTTPS traffic (encrypted) |
| `dns` | DNS queries/responses |
| `arp` | ARP packets |
| `icmp` | Ping packets |
| `ftp` | FTP traffic |
| `smtp` | Email (SMTP) |
| `pop` | POP3 email |
| `imap` | IMAP email |
| `dhcp` | DHCP traffic |

### Common Ports

Every protocol usually uses a port:

| Port | Service |
| --- | --- |
| 80 | HTTP |
| 443 | HTTPS |
| 21 | FTP |
| 22 | SSH |
| 25 | SMTP |
| 53 | DNS |
| 110 | POP3 |
| 143 | IMAP |

## Practical Steps / Commands

To find HTTP packets by port:

```text
tcp.port == 80
```

### Filter by IP Address

To see only traffic for one IP address, for example `192.168.1.10`:

```text
ip.addr == 192.168.1.10
```

Only packets coming **from** that IP:

```text
ip.src == 192.168.1.10
```

Only packets going **to** that IP:

```text
ip.dst == 192.168.1.10
```

### Combining Filters

Find HTTP traffic from a specific IP:

```text
http && ip.addr == 192.168.1.10
```

Find DNS from a specific IP:

```text
dns && ip.src == 192.168.1.10
```

Find HTTP on port 80:

```text
http && tcp.port == 80
```

## Skills Demonstrated

- Applying a filter from the right-click menu and the Analyze menu.
- Preparing a complex filter step by step before applying it.
- Adding a field as a column in the packet list.
- Following an HTTP stream to read the request and response.
- Filtering by protocol, port, and IP address, and combining filters with `&&`.

## Key Takeaways

- Display filters cut a large capture down to only the traffic you need.
- `ip.addr`, `ip.src`, and `ip.dst` filter by address and direction.
- Combining filters with `&&` narrows results further, for example one protocol from one IP.
- Follow Stream turns many packets into one readable conversation.
