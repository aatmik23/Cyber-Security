# Wireshark Packet Navigation

## Objective

To move around a capture in Wireshark: go to packets, find packets, mark packets, add comments, export packets and objects, and read Expert Info.

## Tools Used

- Wireshark

## What I Did

1. Used the **Go** menu to view specific packets.
2. Used **Edit → Find Packet** to search the capture. This functionality accepts four types of inputs: Display filter, Hex, String, and Regex. String and regex are commonly used, with case insensitivity available. The search covers the packet list, packet details, and packet bytes.

![Wireshark Find Packet bar searching for POST](../../assets/Pasted%20image%2020260804161012.png)

*Figure: Find Packet bar set to search packet details for the string `POST`.*

3. Marked packets with **Edit → Mark Packet**, so they stand out in the packet list.

![Wireshark packet list with marked packets](../../assets/Pasted%20image%2020260804161147.png)

*Figure: Marked packets highlighted in the packet list among the TCP and HTTP traffic.*

4. Added packet comments. The comment appears in the packet details under Packet comments.

![Wireshark packet comment in the packet details](../../assets/Pasted%20image%2020260804164337.png)

*Figure: Packet comments section showing the "Demo" and "Comment Test 2" comments.*

5. Noted how to export packets: **File → Export Specified Packets → Selected**.
6. Noted **Export Objects (Files)**, which exports files from streams such as DICOM, IMF, and TFTP.
7. Noted the time display option: **View → Time Display Format** for time and date.
8. Checked **Expert Info** for warnings and errors in the capture.

![Wireshark Expert Info list with severities](../../assets/Pasted%20image%2020260804171253.png)

*Figure: Expert Info showing Note and Chat entries, including duplicate ACK, retransmissions, and connection events.*

## Findings

Expert Info groups messages by severity and colour:

| Severity | Colour | Info |
| --- | --- | --- |
| **Chat** | **Blue** | Information on usual workflow |
| **Note** | **Cyan** | Notable events like application error codes |
| **Warn** | **Yellow** | Warnings like unusual error codes or problem statements |
| **Error** | **Red** | Problems like malformed packets |

| Group | Info | Group | Info |
| --- | --- | --- | --- |
| **Checksum** | Checksum errors | **Deprecated** | Deprecated protocol usage |
| **Comment** | Packet comment detection | **Malformed** | Malformed packet detection |

- The Expert Info screenshot shows Note entries for a duplicate ACK and suspected retransmissions, Chat entries for the connection start (SYN), the SYN+ACK reply on server port 80, the `GET /download.html` request, and the connection finish (FIN), plus a Comment entry for the packet comments.

## What I Learned

- Find Packet searches by display filter, hex, string, or regex across all three panes.
- Marking packets and adding comments keeps important packets easy to find again.
- Expert Info summarises problems by severity, from Chat to Error.

## Conclusion

Navigation tools make a large capture manageable: find, mark, comment, export, and check Expert Info.
