# Routing Protocols

## Overview

Routing protocols help routers choose the best path for packets. RIP, OSPF, and EIGRP are mostly used inside one organisation. BGP is used between organisations on the Internet. The routing algorithms themselves are beyond the scope of this room.

## Key Concepts

### RIP (Routing Information Protocol)

RIP is a simple routing protocol often used in small networks. Routers share information about the networks they can reach and the number of hops (routers) required to get there. Each router builds a routing table from this information, choosing the routes with the fewest hops to reach each destination.

### OSPF (Open Shortest Path First)

OSPF is smarter. Instead of counting routers, it looks at the **cost** of each path. Cost depends on things like bandwidth and link speed.

```text
      Slow Link
A ------------ B
 \            /
  \          /
   \        /
    C------
     Fast Link
```

Even if the bottom path has more routers, OSPF may choose it because it is **faster**.

**Easy memory:** **OSPF = Chooses the fastest path, not just the shortest.**

### EIGRP (Enhanced Interior Gateway Routing Protocol)

EIGRP is a Cisco proprietary routing protocol, the smart decision maker. It looks at many things: bandwidth, delay, reliability, and load. Imagine choosing a road. Instead of asking only "Is it short?", EIGRP asks: Is it fast? Is there traffic? Is it reliable? Then it chooses the best one.

**Easy memory:** **EIGRP = Smart router that checks many factors.**

### BGP (Border Gateway Protocol)

BGP is the Internet's GPS, and it is completely different. The others (RIP, OSPF, EIGRP) are mostly used **inside one organisation**, such as the Google network or the Amazon network. BGP is used **between organisations**:

```text
Google
    │
    │ BGP
    ▼
Airtel
    │
    │ BGP
    ▼
Jio
    │
    │ BGP
    ▼
Cloudflare
```

The Internet is made of thousands of networks called **Autonomous Systems (AS)**. BGP tells them: "To reach Google's network, send traffic this way." Without BGP, the Internet would not know how to send traffic between different companies.

**Easy memory:** **BGP = Internet routing protocol.**

### Summary

| Protocol | Easy Meaning | Used Where |
| --- | --- | --- |
| **RIP** | Counts hops (routers) | Small networks |
| **OSPF** | Chooses the lowest-cost (usually fastest) path | Large enterprise networks |
| **EIGRP** | Uses multiple factors (bandwidth, delay, etc.) to choose a path | Primarily Cisco environments |
| **BGP** | Routes traffic between different organisations on the Internet | The Internet |

## Key Takeaways

- RIP counts hops. OSPF chooses the lowest-cost path. EIGRP checks several factors.
- BGP routes traffic between Autonomous Systems and makes the Internet work.
