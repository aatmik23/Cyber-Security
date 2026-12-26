# OSI Model

## Overview

OSI stands for Open Systems Interconnection. It is a framework that describes how communications should occur in a computer network. It has seven layers.

## Key Concepts

The layers, from bottom to top, are:

- Physical Layer
- Data Link Layer
- Network Layer
- Transport Layer
- Session Layer
- Presentation Layer
- Application Layer

Memory aid: **Please Do Not Throw Spinach Pizza Away**.

### Layer 1: Physical Layer

This layer is the physical connection between devices. Data is transferred over a wire as an electrical, optical, or wireless signal.

### Layer 2: Data Link Layer

This layer represents the protocol that enables data transfer between nodes on the same network segment. It is the agreement between different systems on how to communicate. Layer 2 includes Ethernet (802.3) and WiFi (802.11). Ethernet and WiFi addresses are six bytes, usually expressed in hexadecimal. Two hexadecimal digits make one byte. The frame carries a destination MAC address and a source MAC address.

![Wireshark packet showing Ethernet source and destination MAC addresses](../../assets/Pasted%20image%2020260803012543.png)

*Figure: Wireshark view of a 120-byte packet with the Ethernet II source MAC address highlighted in the packet bytes.*

### Layer 3: Network Layer

Layer 3 is concerned with sending data between different networks. The network layer handles logical addressing and routing, finding a path to transfer the network packets between the diverse networks. Protocols at this layer include Internet Protocol (IP), Internet Control Message Protocol (ICMP), and Virtual Private Network (VPN) protocols such as IPSec and SSL/TLS.

### Layer 4: Transport Layer

This layer enables end-to-end communication between running applications on different hosts. It can support functions like flow control, segmentation, and error correction.

### Layer 5: Session Layer

This layer is responsible for establishing, maintaining, and synchronising communication between applications running on different hosts. It initialises the connection and negotiates the necessary parameters for the session. Examples are Network File System (NFS) and Remote Procedure Call (RPC).

| Layer | Think of it as | Job |
| --- | --- | --- |
| **Session Layer (5)** | Managing the conversation | Starts, maintains, and ends the conversation |
| **Transport Layer (4)** | Delivering each sentence | Breaks data into pieces, delivers them reliably, and puts them back together |

### Layer 6: Presentation Layer

This layer makes sure data is delivered in a form the application layer can understand. It handles data encoding, compression, and encryption.

### Layer 7: Application Layer

This layer provides network services directly to end-user applications. A browser would use the protocol to request a file, submit a form, or upload a file. Examples include HTTP, FTP, DNS, POP3, SMTP, and IMAP.

![Table of the seven OSI layers with functions and example protocols](../../assets/Pasted%20image%2020260803014144.png)

*Figure: OSI layer summary — layer number, name, main function, and example protocols and standards.*

## Key Takeaways

- The OSI model has seven layers, from Physical (1) to Application (7).
- Layer 2 uses MAC addresses on the same segment. Layer 3 uses logical addressing and routing between networks.
- Layer 4 gives end-to-end communication between applications.
