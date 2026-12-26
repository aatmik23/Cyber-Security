# Tcpdump Advanced Filtering

## Objective

To filter packets by length, by individual header bytes, and by TCP flags, and to test a length filter on a capture file.

## Tools Used

- Tcpdump
- Capture file: `traffic.pcap`

## What I Did

1. Noted the length filters: `greater LENGTH` filters packets with a length greater than or equal to the specified length, and `less LENGTH` filters packets with a length less than or equal to the specified length.
2. Ran a length filter on the capture, showing the first 5 matching packets without name resolution:

![Terminal showing a tcpdump greater length filter](../../assets/Pasted%20image%2020260805003403.png)

*Figure: `tcpdump -r traffic.pcap -c 5 -n greater 15000` showing large HTTP packets from 185.117.80.53.*

3. Studied header byte filters and TCP flag filters, as recorded below.

## Findings

- The matching packets were HTTP traffic from `185.117.80.53` port 80 to `192.168.124.137` port 60518, with lengths such as 20820 and 15268.
- Filter expressions follow the `pcap-filter` syntax. The operators `&`, `|`, and `!` are available.

### Header Bytes

The form is `proto[expr:size]`:

- `proto` refers to the protocol. For example, `arp`, `ether`, `icmp`, `ip`, `ip6`, `tcp`, and `udp` refer to ARP, Ethernet, ICMP, IPv4, IPv6, TCP, and UDP respectively.
- `expr` indicates the byte offset, where `0` refers to the first byte.
- `size` indicates the number of bytes that interest us, which can be one, two, or four. It is optional and is one by default.

### Example: `ether[0] & 1 != 0`

- `ether` is the Ethernet header, and `[0]` is the **first byte** of the Ethernet header.
- The Ethernet header begins with the **destination MAC address**, so `ether[0]` is the **first byte of the destination MAC address**.

```text
Destination MAC:
01:00:5e:00:00:fb

First byte = 01
Binary      = 00000001
```

`1` in binary is `00000001`. The `&` (bitwise AND) compares each bit:

```text
00000001   (first byte)
00000001   (& 1)
--------
00000001
```

The result is `1`. Since `1 != 0`, the filter matches.

### Example: `ip[0] & 0xf != 5`

The first byte of an IPv4 header contains **two fields**:

```text
0100 0101
^^^^ ^^^^
 |      |
 |      +---- IHL (Internet Header Length)
 |
 +----------- Version
```

For a normal IPv4 packet, `01000101` means `0100` is Version 4 and `0101` is IHL = 5. The mask `0xf` is 15 in decimal, or `00001111` in binary. It keeps only the **last four bits**:

```text
01000101
00001111
--------
00000101
```

The result is `5`. Then `5 != 5` is false, so the packet is ignored.

### TCP Flags

Use `tcp[tcpflags]` to refer to the flags field. The following flags are available to compare with:

- `tcp-syn` — SYN (Synchronize)
- `tcp-ack` — ACK (Acknowledge)
- `tcp-fin` — FIN (Finish)
- `tcp-rst` — RST (Reset)
- `tcp-push` — Push

Examples:

- `tcpdump "tcp[tcpflags] == tcp-syn"` captures packets with **only** the SYN flag set, while all the other flags are unset.
- `tcpdump "tcp[tcpflags] & tcp-syn != 0"` captures packets with **at least** the SYN flag set.
- `tcpdump "tcp[tcpflags] & (tcp-syn|tcp-ack) != 0"` captures packets with **at least** the SYN **or** ACK flags set.

## What I Learned

- Length filters quickly find unusually large packets in a capture.
- Header byte filters with bitwise AND can test single bits, such as the first bit of a MAC address or the IHL field.
- `tcp[tcpflags]` filters packets by exact flag combinations.

## Conclusion

Advanced filters go beyond hosts and ports. They can match packet length, header bytes, and TCP flags.
