# Wireshark Packet Filtering

## Objective

To filter packets in Wireshark by protocol, port, and IP address, and to use the right-click filter options and Follow Stream.

## Tools Used

- Wireshark
- Capture file: `Exercise.pcapng`

## What I Did

1. Noted the ways to build a filter: the right-click menu, or **Analyse → Apply as Filter**.
2. Studied the **Conversation Filter**, which focuses on IP addresses and port numbers.
3. Studied **Prepare as Filter**. It lets you **build a display filter without applying it immediately**. This is useful when you are creating a complex filter step by step.
4. Studied **Apply as Column**. It adds the selected field as a **new column** in the packet list, so you can see that information for every packet without opening each one.
5. Used **Follow Stream** to read a full HTTP conversation.

![Wireshark Follow HTTP Stream showing a request and response](../../assets/Pasted%20image%2020260804183707.png)

*Figure: Follow HTTP Stream — `GET /download.html` to www.ethereal.com and the `HTTP/1.1 200 OK` response from Apache.*

## Findings

- The stream shows the request `GET /download.html HTTP/1.1` with `Host: www.ethereal.com`, and the response `HTTP/1.1 200 OK` from an Apache server, with `Content-Length: 18070` and an `ETag` header.
- Common protocol filters:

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

- Every protocol usually uses a port:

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

- To find HTTP packets by port:

```text
tcp.port == 80
```

- To filter by IP address, for example only packets involving `192.168.1.10`:

```text
ip.addr == 192.168.1.10
```

Only packets **from** that IP:

```text
ip.src == 192.168.1.10
```

Only packets **going to** that IP:

```text
ip.dst == 192.168.1.10
```

- Combining filters:

```text
http && ip.addr == 192.168.1.10
```

```text
dns && ip.src == 192.168.1.10
```

```text
http && tcp.port == 80
```

## What I Learned

- Display filters can match a protocol, a port, an IP address, or a combination with `&&`.
- Prepare as Filter builds a filter step by step, Apply as Column adds a field to the packet list, and Follow Stream shows the whole conversation.

## Conclusion

Filtering turns a large capture into a short list of relevant packets, and Follow Stream reads the conversation in full.
