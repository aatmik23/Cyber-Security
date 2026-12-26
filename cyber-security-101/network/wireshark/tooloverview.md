# Wireshark Tool Overview

## Objective

To learn the Wireshark interface and its main features: the toolbar, display filter, capture interfaces, colouring rules, traffic sniffing, merging PCAP files, and capture file properties.

## Tools Used

- Wireshark 4.4.9

## What I Did

1. Studied what Wireshark is used for. It is a powerful traffic analyser tool for:
   - Detecting and troubleshooting network problems, such as network load failure points and congestion.
   - Detecting security anomalies, such as rogue hosts, abnormal port usage, and suspicious traffic.
   - Investigating and learning protocol details, such as response codes and payload data.
2. Learned the main parts of the GUI:

| Part | Purpose |
| --- | --- |
| **Toolbar** | The main toolbar contains multiple menus and shortcuts for packet sniffing and processing, including filtering, sorting, summarising, exporting, and merging. |
| **Display Filter Bar** | The main query and filtering section. |
| **Recent Files** | List of the recently investigated files. You can recall listed files with a double-click. |
| **Capture Filter and Interfaces** | Capture filters and available sniffing points (network interfaces). The network interface is the connection point between a computer and a network. The software connection (e.g., lo, eth0, and ens33) enables networking hardware. |
| **Status Bar** | Tool status, profile, and numeric packet information. |

![Wireshark start screen with labelled interface parts](../../assets/Pasted%20image%2020260804134209.png)

*Figure: Wireshark start screen — Toolbar, Display filter, Recent files, Capture filter and interfaces, and Status bar.*

3. Opened a capture file to see the packet list, packet details, and packet bytes panes.

![Wireshark capture view with packet list, details, and bytes](../../assets/Pasted%20image%2020260804134314.png)

*Figure: Open capture http1.pcapng — Packet list, Packet details, Packet bytes, and the total packet count.*

4. Studied colouring rules. There are temporary rules that are only available during a program session, and permanent rules that are saved in the preference file. Use the **View → Coloring Rules** menu to create permanent colouring rules. The **View → Conversation Filter** menu is covered in TASK-5.
5. Noted traffic sniffing controls: the blue button starts the capture and the red button stops it.
6. Merged PCAP files with **File → Merge**.

![Wireshark packet list with colouring rules applied](../../assets/Pasted%20image%2020260804135329.png)

*Figure: Packet list with colouring rules highlighting alternate TCP packets.*

7. Checked the capture file properties. A **PCAP** (or **PCAPNG**) file is simply a **packet capture file**. View its details with **Statistics → Capture File Properties**, or by clicking the **pcap icon located on the left bottom**. The details include the file hash and capture file comments.

![Wireshark Capture File Properties window](../../assets/Pasted%20image%2020260804143933.png)

*Figure: Capture File Properties for Exercise.pcapng — file hashes, format, first and last packet times, and capture comments.*

## Findings

- The start screen lists recent files such as `http1.pcapng` (26 KB) and `Exercise.pcapng` (107 MB), and capture interfaces including `eth0`, `any`, `Loopback: lo`, `docker0`, and `bluetooth-monitor`.
- The open capture shows 43 packets and 1 comment in the status bar.
- The Capture File Properties for `Exercise.pcapng` show a length of 112 MB, SHA256, RIPEMD160, and SHA1 hashes, pcapng format, Ethernet encapsulation, first packet 2004-05-13, last packet 2022-05-18, and OS Linux 5.13.0-1022-aws.
- Knowing the file details is helpful, especially when working with multiple pcap files. The file hash, capture time, comments, interface, and statistics help identify, classify, and prioritise a file.

## What I Learned

- The interface is built around the toolbar, display filter bar, packet list, packet details, and packet bytes.
- Colouring rules, merging, and capture file properties help organise and identify captures.

## Conclusion

This overview covered the Wireshark GUI, starting and stopping a capture, colouring rules, merging PCAP files, and reading capture file properties.
