# IP Addresses and Subnetting

## Overview

An IPv4 address is 32 bits long. It is written as four octets, and each octet is 8 bits. These notes cover the parts of an address, network interfaces, private address ranges, and routing.

## Key Concepts

![Diagram of the four octets in an IPv4 address](../../assets/Pasted%20image%2020260803121736.png)

*Figure: IPv4 address 192.168.1.1 split into four octets, each with a value from 0 to 255.*

- `192.168.1.0` is the network address, while `192.168.1.255` is the broadcast address.
- Sending to the broadcast address targets all the hosts on the network.

### Network Interfaces

Example interface output:

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536
    inet 127.0.0.1/8

2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
    inet 192.168.1.100/24

3: wlan0: <BROADCAST,MULTICAST> mtu 1500
    inet 192.168.1.105/24
```

- **`lo`** is the **loopback interface**. It is used for communication within the same computer, with the IP address `127.0.0.1`.
- **`eth0`** is a wired Ethernet interface. Its address `inet 192.168.1.100/24` means the IP address is **192.168.1.100** and the subnet mask is **/24**, equivalent to **255.255.255.0**.
- **`wlan0`** is a Wi-Fi interface.
- **`inet`** shows the **IPv4 address** assigned to the interface, for example `inet 192.168.1.100/24`.

### Private IP Addresses

RFC 1918 defines the following three ranges of private IP addresses:

- `10.0.0.0` – `10.255.255.255` (`10/8`)
- `172.16.0.0` – `172.31.255.255` (`172.16/12`)
- `192.168.0.0` – `192.168.255.255` (`192.168/16`)

A router must have a public IP address and must support Network Address Translation (NAT) for private hosts to reach the Internet.

### Routing

A router forwards data packets to the proper network. Usually, a data packet passes through multiple routers before it reaches its final destination. Routing works at layer 3. Each router sends the packet to the best next network, so the packet gets closer to its destination.

## Key Takeaways

- An IPv4 address has four octets, each from 0 to 255.
- The network address and broadcast address identify the network and all its hosts.
- Private addresses come from the three RFC 1918 ranges and need NAT to reach the Internet.
