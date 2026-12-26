# Encapsulation

## Overview

Encapsulation is the process where every layer adds a header, and sometimes a trailer, to the unit of data it receives. It then sends the encapsulated unit to the layer below.

## Key Concepts

1. **Application data:** The user inputs the data they want to send into the application, for example an instant message, and hits the send button. The application protocol is used at this stage.
2. **Transport protocol segment or datagram:** The transport layer adds the proper header information and creates the TCP segment or UDP datagram. This segment is sent to the layer below it, the network layer.
3. **Network packet:** The network layer adds an IP header to the received TCP segment or UDP datagram. The IP **packet** is sent to the layer below it, the data link layer.
4. **Data link frame:** Ethernet or WiFi receives the IP packet and adds the proper header and trailer, creating a **frame**.

![Diagram showing headers added at each layer during encapsulation](../../assets/Pasted%20image%2020260803132950.png)

*Figure: Encapsulation — Application Data gains a TCP/UDP header, then an IP header, then an Ethernet/WiFi header and trailer.*

## Key Takeaways

- Each layer wraps the data from the layer above with its own header.
- The data unit changes name as it moves down: data, segment or datagram, packet, then frame.
- Only the data link layer adds both a header and a trailer.
