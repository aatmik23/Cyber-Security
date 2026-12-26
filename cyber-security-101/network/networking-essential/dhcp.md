# DHCP (Dynamic Host Configuration Protocol)

## Objective

To understand how a host gets its network configuration automatically, and to read the four DHCP messages in a capture.

## Tools Used

- tshark
- Capture file: `DHCP-G5000.pcap`

## What I Did

1. Noted what a host needs configured on a network: an IP address with a subnet mask, a router (or gateway), and a DNS server.
2. Studied the four-step DORA process: Discover, Offer, Request, Acknowledge.

![Diagram of the DHCP DORA steps](../../assets/Pasted%20image%2020260803162405.png)

*Figure: The four DHCP steps — D: Discover, O: Offer, R: Request, A: Acknowledge.*

3. Read what each message does:

![Text describing the four DHCP messages](../../assets/Pasted%20image%2020260803162453.png)

*Figure: DHCP messages explained — Discover, Offer, Request, and Acknowledge.*

4. Followed the exchange between the client and the server.

![Diagram of DHCP messages between client and server](../../assets/Pasted%20image%2020260803162612.png)

*Figure: DHCP exchange — DHCPDISCOVER and DHCPREQUEST from the client, DHCPOFFER and DHCPACK from the server.*

5. Read the capture with tshark:

```shell-session
user@TryHackMe$ tshark -r DHCP-G5000.pcap -n
    1   0.000000      0.0.0.0 → 255.255.255.255 DHCP 342 DHCP Discover - Transaction ID 0xfb92d53f
    2   0.013904 192.168.66.1 → 192.168.66.133 DHCP 376 DHCP Offer    - Transaction ID 0xfb92d53f
    3   4.115318      0.0.0.0 → 255.255.255.255 DHCP 342 DHCP Request  - Transaction ID 0xfb92d53f
    4   4.228117 192.168.66.1 → 192.168.66.133 DHCP 376 DHCP ACK      - Transaction ID 0xfb92d53f
```

## Findings

- DHCP is an application-level protocol that relies on UDP. The server listens on UDP port 67, and the client sends from UDP port 68.
- **DHCP Discover:** The client broadcasts a DHCPDISCOVER message seeking the local DHCP server, if one exists.
- **DHCP Offer:** The server responds with a DHCPOFFER message with an IP address available for the client to accept.
- **DHCP Request:** The client responds with a DHCPREQUEST message to indicate that it has accepted the offered IP.
- **DHCP Acknowledge:** The server responds with a DHCPACK message to confirm that the offered IP address is now assigned to this client.
- In the capture, the client `0.0.0.0` broadcast to `255.255.255.255`, and the server `192.168.66.1` offered and confirmed `192.168.66.133`. All four packets share transaction ID `0xfb92d53f`.
- In the first and third packets, the client sends to the broadcast MAC address.

## What I Learned

- DHCP gives a host its IP address, subnet mask, gateway, and DNS server automatically.
- The DORA sequence is easy to recognise in a capture by the four message names and the shared transaction ID.

## Conclusion

The capture shows a full DORA exchange ending with `192.168.66.133` assigned to the client.
