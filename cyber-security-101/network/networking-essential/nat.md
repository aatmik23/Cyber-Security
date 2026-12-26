# NAT (Network Address Translation)

## Overview

NAT uses **one public IP address** to provide Internet access to **many private IP addresses**. The router rewrites the source address and keeps a table so replies can find the right device.

## Key Concepts

Before NAT, a packet from a private host looks like this:

```text
Source IP = 192.168.1.10
Destination = Google
```

After NAT, the source becomes the router's public IP:

```text
Source IP = 49.36.10.50   ← Router's public IP
Destination = Google
```

Google never sees `192.168.1.10`. It only sees `49.36.10.50`.

### NAT Table

The router keeps a table that maps each internal device to the public IP and a port:

| Internal Device | Public IP | Port |
| --- | --- | --- |
| 192.168.1.10 | 49.36.10.50 | 50001 |
| 192.168.1.11 | 49.36.10.50 | 50002 |
| 192.168.1.12 | 49.36.10.50 | 50003 |

## Key Takeaways

- Many private hosts share one public IP address through NAT.
- The NAT table uses ports to tell the internal devices apart.
