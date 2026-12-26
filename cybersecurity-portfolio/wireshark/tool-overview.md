# Wireshark Tool Overview

| Item | Details |
| --- | --- |
| Lab | Wireshark tool overview |
| Tools | Wireshark 4.4.9, PCAP/PCAPNG capture files |
| Skills demonstrated | Reading the Wireshark interface, starting and stopping a capture, merging capture files, checking capture file properties |

## Overview

Wireshark is a powerful traffic analyser tool. It is used to:

- Detect and troubleshoot network problems, such as network load failure points and congestion.
- Detect security anomalies, such as rogue hosts, abnormal port usage, and suspicious traffic.
- Investigate and learn protocol details, such as response codes and payload data.

## Key Concepts

### The Wireshark Interface

| Part | What it does |
| --- | --- |
| **Toolbar** | Contains menus and shortcuts for packet sniffing and processing, including filtering, sorting, summarising, exporting, and merging. |
| **Display Filter Bar** | The main query and filtering section. |
| **Recent Files** | Lists recently investigated files. Double-click a file to open it again. |
| **Capture Filter and Interfaces** | Shows capture filters and available sniffing points (network interfaces). A network interface is the connection point between a computer and a network. The software connection (for example `lo`, `eth0`, and `ens33`) enables networking hardware. |
| **Status Bar** | Shows tool status, profile, and numeric packet information. |

![Wireshark welcome screen with the toolbar, display filter, recent files, capture interfaces, and status bar labelled](../../cyber-security-101/assets/Pasted%20image%2020260804134209.png)

*Figure: The Wireshark 4.4.9 welcome screen. The toolbar, display filter bar, recent files (`http1.pcapng` and `Exercise.pcapng`), capture filter and interfaces (`eth0`, `any`, `Loopback: lo`, `docker0`, `bluetooth-monitor`, `nflog`), and status bar are labelled.*

When a capture file is open, the window shows three main panes:

- **Packet list** — one row per packet, with number, time, source, destination, protocol, length, and info.
- **Packet details** — the decoded layers of the selected packet.
- **Packet bytes** — the raw bytes of the selected packet in hex and ASCII.

The status bar shows the file name, the total number of packets, and any added comments.

![Open capture file showing the packet list, packet details, and packet bytes panes](../../cyber-security-101/assets/Pasted%20image%2020260804134314.png)

*Figure: The `http1.pcapng` capture open in Wireshark. The packet list (top), packet details (bottom left), and packet bytes (bottom right) are labelled. The status bar shows 43 packets and 1 comment.*

### Colouring Rules

Colouring rules highlight packets in the packet list. There are two types:

- **Temporary rules** — only available during the current program session.
- **Permanent rules** — saved in the preference file.

Use **View → Coloring Rules** to create permanent colouring rules.

**View → Conversation Filter** is covered in the packet filtering notes.

### Traffic Sniffing

Use the blue button to start a capture and the red button to stop it.

### PCAP Files

A **PCAP** (or **PCAPNG**) file is simply a packet capture file.

### Merge PCAP Files

Use **File → Merge** to merge capture files into one file.

![Packet list with alternating light and dark rows after merging capture files](../../cyber-security-101/assets/Pasted%20image%2020260804135329.png)

*Figure: The packet list after merging. Packets from `145.254.160.237` and `65.208.228.223` are shown with alternating row colours, which makes packets from the merged files easy to tell apart.*

### Capture File Properties

Knowing the file details is helpful. When working with multiple PCAP files, you sometimes need to recall the file details — file hash, capture time, capture file comments, interface, and statistics — to identify, classify, and prioritise a file.

View the details with **Statistics → Capture File Properties**, or by clicking the PCAP icon at the bottom left.

![Capture File Properties window for Exercise.pcapng showing file hashes and capture times](../../cyber-security-101/assets/Pasted%20image%2020260804143933.png)

*Figure: Capture File Properties for `/home/ubuntu/Desktop/Exercise.pcapng` (112 MB). It shows the SHA256, RIPEMD160, and SHA1 hashes, the pcapng format, Ethernet encapsulation, first packet time (2004-05-13 10:17:07), last packet time (2022-05-18 07:29:39), and the capture OS (Linux 5.13.0-1022-aws).*

## Practical Steps

1. Open Wireshark and pick a network interface, or open a recent capture file.
2. Start the capture with the blue button and stop it with the red button.
3. Read the packet list, packet details, and packet bytes panes.
4. Use **View → Coloring Rules** to highlight packets of interest.
5. Use **File → Merge** to combine capture files.
6. Use **Statistics → Capture File Properties** to check the file hash, capture time, and comments.

## Skills Demonstrated

- Identifying the main parts of the Wireshark interface.
- Starting and stopping a packet capture.
- Merging PCAP files.
- Checking capture file properties, including file hashes.

## Key Takeaways

- Wireshark helps find network problems, security anomalies, and protocol details.
- The packet list, packet details, and packet bytes panes show the same packet at three levels of detail.
- Colouring rules and merged captures make large packet lists easier to read.
- Capture file properties, especially the file hash, help identify and classify a capture file.
