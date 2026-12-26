# Types of Firewalls

## Overview

This note covers stateless firewalls, stateful firewalls, and proxy firewalls. A comparison table at the end also includes next-generation firewalls.

## Key Concepts

### Stateless Firewall

A stateless firewall checks each packet independently using predefined rules. It works mainly at Layer 3 and Layer 4.

- It does not remember previous connections.
- It is faster because it has no connection tracking.
- It cannot make decisions based on previous packets.

**Example:** If it blocks one packet from an IP, it does not remember that decision for future packets.

### Stateful Firewall

A stateful firewall tracks active connections. It stores their information in a state table.

- It mainly operates at Layer 3 and Layer 4.
- It remembers previous packets and connections.
- It allows or blocks future packets based on connection history.
- It is more secure, but it uses more resources than a stateless firewall.

**Example:** If a connection is allowed, future packets belonging to that connection can be automatically allowed. This is because the firewall remembers the connection.

### Proxy Firewall

A proxy firewall acts as an intermediary between the client and the destination server. The client does not communicate directly with the server.

```text
Client → Proxy Firewall → Internet/Server
              ↓
         Inspects traffic
```

Suppose you visit a website:

```text
You → Proxy Firewall → Website
```

- It works mainly at Layer 7 (Application Layer).
- It acts as an intermediary.
- It can inspect application-level data, such as HTTP requests.
- It can block specific websites, URLs, or content.
- It can hide the client's IP address from the destination.
- It provides more detailed inspection than basic packet filtering.

### Comparison

![Comparison of firewall types](../../assets/Pasted%20image%2020260810215402.png)

*Figure: Comparison table: stateless firewalls do basic filtering with no track of previous connections; stateful firewalls recognize traffic by patterns and monitor connections; proxy firewalls inspect packet data, filter content, control applications, and decrypt and inspect SSL/TLS packets; next-generation firewalls provide advanced threat protection with an intrusion prevention system, identify anomalies by heuristic analysis, and decrypt and inspect SSL/TLS packets.*

## Key Takeaways

- A stateless firewall checks each packet on its own.
- A stateful firewall remembers connections in a state table.
- A proxy firewall sits between the client and the server at Layer 7.
- Next-generation firewalls add advanced threat protection and an intrusion prevention system.
