# ICMP and Troubleshooting

## Objective

To use ICMP for network diagnostics: test connectivity with `ping`, read the Echo Request and Echo Reply packets, and understand how `traceroute` uses TTL.

## Tools Used

- ping
- traceroute / tracert
- Wireshark
- Capture file: `ICMP-ping.pcapng`

## What I Did

1. Noted the two main tools. `ping` uses ICMP to test connectivity to a target system and measures the round-trip time (RTT). `traceroute` is called `traceroute` on Linux and UNIX-like systems and `tracert` on MS Windows systems. It uses ICMP to discover the route from your host to the target.
2. Checked the request packet. Ping sends an ICMP Echo Request (ICMP Type `8`).

![Wireshark view of an ICMP Echo Request packet](../../assets/Pasted%20image%2020260803165519.png)

*Figure: ICMP Echo Request, Type 8, from 192.168.66.89 to 192.168.11.1 in Wireshark.*

3. Checked the reply packet. The computer on the receiving end responds with an ICMP Echo Reply (ICMP Type `0`).

![Wireshark view of an ICMP Echo Reply packet](../../assets/Pasted%20image%2020260803165547.png)

*Figure: ICMP Echo Reply, Type 0, from 192.168.11.1 back to 192.168.66.89, with a response time of 23.903 ms.*

4. Ran ping with `-c 4` to tell the `ping` command to stop after sending four packets:

```shell-session
user@TryHackMe$ ping 192.168.11.1 -c 4
PING 192.168.11.1 (192.168.11.1) 56(84) bytes of data.
64 bytes from 192.168.11.1: icmp_seq=1 ttl=63 time=11.2 ms
64 bytes from 192.168.11.1: icmp_seq=2 ttl=63 time=3.81 ms
64 bytes from 192.168.11.1: icmp_seq=3 ttl=63 time=3.99 ms
64 bytes from 192.168.11.1: icmp_seq=4 ttl=63 time=23.4 ms

--- 192.168.11.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 3.805/10.596/23.366/7.956 ms
```

## Findings

- ICMP (Internet Control Message Protocol) is mainly used for network diagnostics and error reporting.
- All 4 packets were received, with 0% packet loss. Ping also calculates the minimum, average, maximum, and standard deviation (mdev) of the round-trip time (RTT).
- The reply packet in Wireshark shows a response time of 23.903 ms and points back to request frame 1.

### Traceroute and TTL

- The Internet Protocol has a field called Time-to-Live (TTL). It indicates the maximum number of routers a packet can travel through before it is dropped.
- When the TTL reaches zero, the router drops the packet and sends an ICMP Time Exceeded message (ICMP Type `11`).
- The default TTL value noted here is 64. It stops packets from getting stuck in a routing loop between routers.

## What I Learned

- Ping is an ICMP Type 8 request and a Type 0 reply.
- Traceroute works because routers send ICMP Time Exceeded messages when TTL reaches zero.

## Conclusion

Ping confirmed that `192.168.11.1` was reachable with no packet loss, and the capture showed both ICMP messages clearly.
