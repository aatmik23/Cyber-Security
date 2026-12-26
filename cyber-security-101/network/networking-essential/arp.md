# ARP (Address Resolution Protocol)

## Objective

To understand how a host finds the MAC address for an IP address on the same LAN, and to read an ARP request and reply in a capture.

## Tools Used

- tcpdump
- Wireshark
- Capture file: `arp.pcapng`

## What I Did

1. Studied the request flow. Host A broadcasts an ARP Request with destination MAC `ff:ff:ff:ff:ff:ff`, so everyone on the LAN receives it.
2. Hosts that do not own the IP ignore it. Host B recognises its own IP and sends an ARP Reply: "My MAC is BB:BB:BB:BB:BB:BB".
3. Host A now knows Host B's MAC address and can send normal Ethernet frames directly to it. Ethernet needs a MAC address to communicate.
4. Read the capture with tcpdump:

```shell-session
user@TryHackMe$ tcpdump -r arp.pcapng -n -v
17:23:44.506615 ARP, Ethernet (len 6), IPv4 (len 4), Request who-has 192.168.66.1 tell 192.168.66.89, length 28
17:23:44.510182 ARP, Ethernet (len 6), IPv4 (len 4), Reply 192.168.66.1 is-at 44:df:65:d8:fe:6c, length 28
```

5. Opened the reply packet in Wireshark to check its fields.

![Wireshark view of an ARP reply packet](../../assets/Pasted%20image%2020260803164348.png)

*Figure: ARP reply in Wireshark — sender 192.168.66.1 at 44:df:65:d8:fe:6c, target 192.168.66.89.*

## Findings

- `ff:ff:ff:ff:ff:ff` is a **special MAC address** called the **broadcast MAC address**.
- The request asked: who-has `192.168.66.1`, tell `192.168.66.89`.
- The reply answered: `192.168.66.1` is-at `44:df:65:d8:fe:6c`.
- In Wireshark, the reply shows hardware type Ethernet (1), protocol type IPv4 (0x0800), hardware size 6, protocol size 4, and opcode reply (2).

## What I Learned

- ARP maps an IP address to a MAC address on the local network.
- The request is broadcast to everyone. The reply goes back to the asking host.

## Conclusion

The capture shows a complete ARP exchange: a broadcast request for `192.168.66.1` and a reply giving its MAC address.
