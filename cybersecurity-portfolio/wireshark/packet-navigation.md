# Packet Navigation in Wireshark

| Item | Details |
| --- | --- |
| Lab | Packet navigation |
| Tools | Wireshark, PCAPNG capture files |
| Skills demonstrated | Finding packets, marking packets, adding packet comments, exporting packets and objects, using Expert Info |

## Overview

Packet navigation means moving through a capture file to view specific packets. Wireshark has tools to find, mark, comment on, and export packets, and to check the capture for problems with Expert Info.

## Key Concepts

### Find Packets

Use **Edit → Find Packet** to search the capture. It accepts four types of input:

- Display filter
- Hex
- String
- Regex

String and regex are commonly used. The search can be case-insensitive, and it can search the packet list, packet details, and packet bytes.

![Find Packet bar searching packet details for the string POST](../../cyber-security-101/assets/Pasted%20image%2020260804161012.png)

*Figure: The Find Packet bar. It is set to search "Packet details" with "Narrow & Wide" scope, the "Case sensitive" box is unchecked, the search type is "String", and the search text is `POST`.*

### Mark Packets

Use **Edit → Mark Packet** to mark packets you want to come back to. Marked packets stand out in the packet list with a dark background.

![Packet list with several marked packets shown with a dark background](../../cyber-security-101/assets/Pasted%20image%2020260804161147.png)

*Figure: Marked packets in the packet list. The marked TCP packets between `10.100.1.33` and `10.10.57.178` have a dark background, so they are easy to find again.*

### Packet Comments

You can add a comment to a packet to note why it matters. The comment appears in the packet details under "Packet comments".

![Packet comments section in the packet details pane](../../cyber-security-101/assets/Pasted%20image%2020260804164337.png)

*Figure: Packet comments in the packet details pane. The comment reads "Demo" and "Comment Test 2" on frame 12 (54 bytes on the wire).*

### Export Packets

Use **File → Export Specified Packets** to export selected packets to a new file.

### Export Objects (Files)

Wireshark can export objects (files) carried in streams, such as DICOM, IMF, and TFTP.

### Time and Date

Use **View → Time Display Format** to change how packet timestamps are shown.

### Expert Info

Expert Info lists notable events in the capture, grouped by severity:

| Severity | Colour | Info |
| --- | --- | --- |
| **Chat** | Blue | Information on usual workflow. |
| **Note** | Cyan | Notable events, like application error codes. |
| **Warn** | Yellow | Warnings, like unusual error codes or problem statements. |
| **Error** | Red | Problems, like malformed packets. |

Expert Info also groups events by type. Examples include:

| Group | Info |
| --- | --- |
| **Checksum** | Checksum errors |
| **Comment** | Packet comment detection |
| **Deprecated** | Deprecated protocol usage |
| **Malformed** | Malformed packet detection |

![Expert Info window listing Note, Chat, and Comment events](../../cyber-security-101/assets/Pasted%20image%2020260804171253.png)

*Figure: Expert Info for the capture. Note events include "Duplicate ACK (#1)" and two "(suspected) spurious retransmission" / "retransmission" entries. Chat events include "Connection finish (FIN)", `GET /download.html HTTP/1.1`, and the SYN and SYN+ACK connection setup on server port 80. A Comment event shows "Packet comments listed below."*

## Practical Steps

1. Use **Go** menu options to jump to specific packets.
2. Use **Edit → Find Packet** and search by display filter, hex, string, or regex.
3. Use **Edit → Mark Packet** to mark packets for later.
4. Add packet comments to record why a packet matters.
5. Use **File → Export Specified Packets** to save selected packets.
6. Export objects (files) from streams where needed.
7. Check **Expert Info** for warnings, errors, and unusual events.

## Skills Demonstrated

- Searching a capture by string, regex, hex, and display filter.
- Marking packets and adding packet comments.
- Exporting selected packets and stream objects.
- Reading Expert Info severities and groups.

## Key Takeaways

- Find Packet with string or regex search is the fastest way to locate a packet.
- Marked packets and comments make a large capture easier to revisit and explain.
- Expert Info gives a quick summary of problems, such as retransmissions and duplicate ACKs, before you inspect packets one by one.
