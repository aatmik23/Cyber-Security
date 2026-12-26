# UDP and TCP

## Overview

UDP and TCP are the two transport layer (layer 4) protocols in these notes. UDP is simple and connectionless. TCP is connection-oriented and starts with a three-way handshake.

## Key Concepts

### UDP

UDP stands for User Datagram Protocol. It is a simple connectionless protocol at layer 4. There is no guarantee that the packet has been received successfully.

A port number uses two octets, so there are 2^16 = 65,536 possible ports. Port **0** is **not used as a normal communication port**. It is reserved for uses such as programming interfaces and testing.

| Port | Service |
| ---: | --- |
| 20, 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP (Email) |
| 53 | DNS |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |

### TCP

TCP stands for Transmission Control Protocol. Being connection-oriented, it opens a connection with a three-way handshake:

1. **SYN Packet:** The client initiates the connection by sending a SYN packet to the server. This packet contains the client's randomly chosen initial sequence number.
2. **SYN-ACK Packet:** The server responds to the SYN packet with a SYN-ACK packet, which adds the initial sequence number randomly chosen by the server.
3. **ACK Packet:** The three-way handshake is completed as the client sends an ACK packet to acknowledge the reception of the SYN-ACK packet.

![Diagram of the TCP three-way handshake](../../assets/Pasted%20image%2020260803132110.png)

*Figure: TCP three-way handshake — SYN from the client, SYN-ACK from the server, then ACK from the client.*

## Key Takeaways

- UDP is connectionless and gives no delivery guarantee.
- TCP is connection-oriented and begins with SYN, SYN-ACK, and ACK.
- A port number is two octets, giving 65,536 possible ports.
