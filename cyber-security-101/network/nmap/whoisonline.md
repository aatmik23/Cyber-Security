# Nmap Host Discovery: Who Is Online

## Overview

Before scanning ports, Nmap can discover which hosts are online. Targets can be given as a range, a subnet, or a hostname, and `-sn` runs host discovery only.

## Key Concepts

### Specifying Targets

- Range: `192.168.0.1-10`
- Subnet: `192.168.0.1/24`, which is equivalent to `192.168.0.0-255`
- Hostname: you can also specify your target by hostname, for example `example.thm`

### Ping Scan

`-sn` finds online hosts without scanning their services:

```shell-session
:~# nmap -sn 192.168.66.0/24
```

When scanning a directly connected network, Nmap starts by sending ARP requests. When a device responds to the ARP request, Nmap labels it "Host is up".

From the notes:

- `192.168.11.1` is live and responded to the ICMP echo (ping) request.
- `192.168.11.2` seems down. Nmap sent two ICMP echo (ping) requests, two ICMP timestamp requests, two TCP packets to port 443 with the SYN flag set, and two TCP packets to port 80 with the ACK flag set. The target did not respond to any. Several ICMP destination unreachable packets were observed from the `192.168.11.151` router.

### Other Discovery Options

- `-PS[portlist]`, `-PA[portlist]`, and `-PU[portlist]` discover live hosts using TCP SYN, TCP ACK, and UDP discovery.
- `-sL` only lists the targets to scan without actually scanning them. For example, `nmap -sL 192.168.0.1/24` will list the 256 targets that will be scanned.

## Practical Steps / Commands

```shell-session
nmap -sn 192.168.66.0/24
nmap -sL 192.168.0.1/24
```

## Key Takeaways

- `-sn` discovers live hosts without discovering the services running on them. This is helpful when you want to find devices on a network without causing much noise.
- `-sL` lists targets only, so you can check the scope before scanning.
