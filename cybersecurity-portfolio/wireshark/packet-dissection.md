# Packet Dissection in Wireshark

| Item | Details |
| --- | --- |
| Lab | Packet dissection (protocol dissection) |
| Tools | Wireshark, PCAPNG capture files (`Exercise.pcapng`, `http1.pcapng`) |
| Skills demonstrated | Reading packet layers, identifying MAC and IP addresses, reading TCP fields, recognising application protocols and HTTP headers |

## Overview

Packet dissection is also known as protocol dissection. It investigates packet details by decoding the available protocols and fields.

Packets consist of 5 to 7 layers based on the OSI model. In Wireshark, a packet is shown in layers such as frame/packet, source MAC, source IP, protocol, protocol errors, application protocol, and application data.

![Packet details and packet bytes for frame 58620 in Exercise.pcapng](../../cyber-security-101/assets/Pasted%20image%2020260804144226.png)

*Figure: Frame 58620 in `Exercise.pcapng` — 66 bytes on the wire. The packet details show Ethernet II (source `02:c8:85:b5:5a:aa`), IPv4 (source `10.100.1.33`, destination `10.10.57.178`), and TCP (source port 48924, destination port 80). The packet bytes pane below shows the same packet in hex and ASCII.*

![Packet details for frame 27 showing reassembled TCP segments and HTTP](../../cyber-security-101/assets/Pasted%20image%2020260804144305.png)

*Figure: Frame 27 — 214 bytes on the wire. The layers are Ethernet II (source `fe:ff:20:00:01:00`, destination `Xerox_00:00:00`), IPv4 (source `216.239.59.99`, destination `145.254.160.237`), TCP (source port 80, destination port 3371), 2 reassembled TCP segments (1590 bytes), Hypertext Transfer Protocol, and line-based text data (`text/html`, 3 lines).*

## Key Concepts

### The Frame (Layer 1)

```text
Frame (Wireshark metadata)
├── Frame Number: 27
├── Arrival Time
├── Frame Length
├── Captured Length
└── ...
```

The **Frame section in Wireshark is not the actual frame**. It is information (metadata) about the captured frame.

### Ethernet II (Layer 2 — Data Link Layer)

```text
Ethernet II
    Destination: Xerox_00:00:00 (00:00:00:00:00:00)
    Source: fe:ff:20:00:01:00
    Type: IPv4 (0x0800)
```

The Type field says which protocol is inside the frame:

| Type value | Protocol |
| --- | --- |
| `0x0800` | IPv4 |
| `0x86DD` | IPv6 |
| `0x0806` | ARP |

```text
Destination MAC : AA:BB:CC:DD:EE:FF
Source MAC      : 11:22:33:44:55:66
Type            : IPv4 (0x0800)
```

The **payload** is the actual data being carried by the Ethernet frame. Think of it as the contents inside a package:

```text
Payload:
    ┌───────────────────────────────┐
    │ IPv4 Packet                   │
    │   ├── TCP Segment             │
    │   │      └── HTTP Data        │
    └───────────────────────────────┘
```

### Internet Protocol Version 4 — IPv4 (Layer 3 — Network Layer)

```text
Source IP      = 192.168.1.15
Destination IP = 142.250.183.78
```

#### Fragmentation Flags

```text
DF = 1
```

DF means: **"Do NOT split this packet."**

- **DF = 0** — fragmentation is allowed.
- **DF = 1** — do not fragment the packet. If the packet is too large for the network, the router drops it and sends an ICMP error back.
- **MF = 1** — more packets are coming.
- **MF = 0** — no more packets.

#### IPv4 Header Fields

| Field | Purpose |
| --- | --- |
| **Version** | IP version (usually IPv4 = 4) |
| **Header Length** | Size of the IP header |
| **Total Length** | Total size of the IP packet (header + data) |
| **Identification** | Used if the packet is fragmented |
| **Flags** | Controls fragmentation (for example "Don't Fragment") |
| **Fragment Offset** | Position of a fragment in the original packet |
| **TTL (Time To Live)** | Number of routers the packet can pass before being discarded |
| **Protocol** | Indicates what is inside the IP packet (TCP = 6, UDP = 17, ICMP = 1) |
| **Header Checksum** | Detects errors in the IP header |
| **Source IP** | IP address of the sender |
| **Destination IP** | IP address of the receiver |
| **Options** | Optional settings (rarely used) |

### Protocol (Layer 4 — Transport Layer)

This layer shows details of the protocol used (TCP/UDP) and the source and destination ports. The Transport layer has two main protocols:

- **TCP** (protocol number 6)
- **UDP** (protocol number 17)

#### Protocol Errors

This continuation of the fourth layer shows specific segments from TCP that needed to be reassembled. In the frame 27 screenshot above, Wireshark shows "[2 Reassembled TCP Segments (1590 bytes): #26(1430), #27(160)]".

#### TCP Header Fields

```text
Transmission Control Protocol
    Source Port: 52345
    Destination Port: 443
    Sequence Number: 1001
    Acknowledgment Number: 5001
    Header Length: 20 bytes
    Flags: SYN, ACK
    Window Size: 64240
    Checksum: 0x1234
```

| Field | Meaning |
| --- | --- |
| **Source Port** | Which application sent the data |
| **Destination Port** | Which application should receive it |
| **Sequence Number** | Position of this data in the TCP stream |
| **Acknowledgment Number** | Confirms received data |
| **Flags** | SYN, ACK, FIN, RST, PSH, etc. |
| **Window Size** | How much data can be received before an acknowledgment is needed |
| **Checksum** | Detects errors in the TCP segment |

### Application Protocol (Layer 5)

| Protocol | What it is used for |
| --- | --- |
| **HTTP** | Browsing websites |
| **HTTPS** | Secure websites |
| **DNS** | Converting domain names to IP addresses |
| **FTP** | File transfer |
| **SMTP** | Sending emails |
| **POP3** | Receiving emails |
| **IMAP** | Managing emails on the server |

### The Full Layer Stack

```text
Frame
│
├── Ethernet II
│     ├── Source MAC
│     └── Destination MAC
│
├── Internet Protocol Version 4
│     ├── Source IP
│     └── Destination IP
│
├── Transmission Control Protocol
│     ├── Source Port
│     ├── Destination Port
│     └── Flags
│
└── Hypertext Transfer Protocol
      ├── GET / HTTP/1.1
      ├── Host: tryhackme.com
      └── User-Agent: Firefox
```

### ETag

An **ETag (Entity Tag)** is an HTTP response header. It uniquely identifies a specific version of a resource, such as a web page, image, CSS file, or JavaScript file.

It helps browsers determine whether a file has changed, so they do not download it again unnecessarily.

## Skills Demonstrated

- Reading a packet layer by layer in the Wireshark packet details pane.
- Identifying source and destination MAC addresses, IP addresses, and ports.
- Explaining IPv4 fragmentation flags (DF and MF) and header fields.
- Explaining TCP header fields, including sequence and acknowledgment numbers.
- Recognising common application protocols and HTTP headers such as ETag.

## Key Takeaways

- Packet dissection means decoding each protocol layer and its fields.
- The Frame section is metadata about the capture, not the actual frame.
- Each layer wraps the next one: Ethernet carries IP, IP carries TCP or UDP, and TCP or UDP carries the application data.
- Reassembled TCP segments show where Wireshark has joined segments back into one stream.
