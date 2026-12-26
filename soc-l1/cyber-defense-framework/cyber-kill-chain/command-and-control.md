# Cyber Kill Chain: Command and Control

## Overview

After installation and persistence, the malware opens a Command and Control channel. Through this channel, the attacker remotely controls and manipulates the victim machine.

## Key Concepts

### C2 Beaconing

Command and Control is also known as **C&C or C2**. C2 beaconing is malicious communication between a C&C server and malware on the infected host. The malware keeps contacting the server for instructions.

The most common ports used today are HTTP ports **80** and **443**, because this traffic blends with normal web traffic.

### DNS Tunneling

C2 can also run over DNS. The infected machine makes constant DNS requests to a DNS server controlled by the attacker. This type of C2 communication is known as DNS tunneling.

**DNS tunneling** is a technique where an attacker hides data or commands inside DNS requests. Normally, DNS converts a domain name into an IP address:

```
google.com → IP address
```

With DNS tunneling, the attacker abuses DNS to send data through DNS queries. Instead of requesting a normal domain:

```
example.com
```

the malware might send something like:

```
aj38fj29dk.example.com
```

The random-looking subdomain carries the hidden data or command.

## Key Takeaways

- C2 is the channel the attacker uses to control the infected host.
- HTTP and HTTPS ports 80 and 443 are common because the traffic looks normal.
- DNS tunneling hides data inside DNS queries, often in long random-looking subdomains.
