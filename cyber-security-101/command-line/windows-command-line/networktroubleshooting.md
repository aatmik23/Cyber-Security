# Network Troubleshooting Commands

## Overview

Command Prompt provides commands to check IP configuration, test connectivity, trace routes, look up DNS records, and view network connections.

## Key Concepts

### `ipconfig`

`ipconfig` shows the Windows IP configuration, including the Ethernet adapter and its connection-specific DNS suffix.

![ipconfig output showing Ethernet adapter configuration](../../assets/Pasted%20image%2020260801221911.png)

*Figure: `ipconfig` shows the Windows IP configuration for the Ethernet adapter.*

`ipconfig /all` shows detailed configuration, such as the description, physical address, and whether DHCP is enabled.

![ipconfig /all output with detailed adapter information](../../assets/Pasted%20image%2020260801222729.png)

*Figure: `ipconfig /all` shows detailed adapter information, including physical address and DHCP status.*

### `ping` and `tracert`

`ping target_name` tests connectivity to a target. `tracert example.com` traces the route to a destination, hop by hop:

```text
Your PC
   |
Hop 1 - Home Router
   |
Hop 2 - ISP Router
   |
Hop 3 - ISP Core Router
   |
Hop 4 - Destination
```

In the screenshot, `tracert example.com` traces the route to example.com [93.184.215.14] over a maximum of 30 hops. Hops 2 to 8 timed out, and later hops responded.

![tracert example.com output showing hops and timeouts](../../assets/Pasted%20image%2020260801223401.png)

*Figure: `tracert example.com` shows each hop on the route, with several requests timed out.*

### `nslookup`

`nslookup example.com` looks up a host or domain and returns its IP address. You can also specify which DNS server to ask:

```text
nslookup example.com 1.1.1.1
```

Here, `example.com` is the domain being looked up, and `1.1.1.1` is the DNS server to ask. `1.1.1.1` is a public DNS server provided by Cloudflare.

```text
Your PC
   |
   v
Cloudflare DNS (1.1.1.1)
   |
   v
example.com -> 93.184.216.34
```

### `netstat`

`netstat` shows current network connections and listening ports.

![netstat output showing active connections](../../assets/Pasted%20image%2020260801225016.png)

*Figure: `netstat` lists active TCP connections and their states.*

Useful options:

- `-a` displays all established connections and listening ports.
- `-b` shows the program associated with each listening port and established connection.
- `-o` reveals the process ID (PID) associated with the connection.
- `-n` uses numerical form for addresses and port numbers.

Combined as `netstat -abon`, these options show the program and PID for each connection. In the screenshot, TCP port 22 is listening, owned by PID 1624 (`sshd.exe`).

![netstat -abon showing sshd.exe listening on port 22](../../assets/Pasted%20image%2020260801225252.png)

*Figure: `netstat -abon` shows `sshd.exe` (PID 1624) listening on TCP port 22.*

## Practical Steps / Commands

```text
ipconfig                  :: show IP configuration
ipconfig /all             :: show detailed IP configuration
ping target_name          :: test connectivity
tracert example.com       :: trace the route hop by hop
nslookup example.com       :: look up a domain's IP address
nslookup example.com 1.1.1.1 :: look up using Cloudflare DNS
netstat                   :: show connections and listening ports
netstat -abon             :: show connections with program and PID
```

## Key Takeaways

- `ipconfig` and `ipconfig /all` show network adapter configuration.
- `ping` tests connectivity and `tracert` shows the route.
- `nslookup` resolves domains, optionally through a chosen DNS server.
- `netstat -abon` links connections and listening ports to programs and PIDs.
