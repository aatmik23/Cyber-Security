# Firewall Rules

## Overview

A firewall rule defines how traffic is handled. Each rule is built from a small set of fields.

## Key Concepts

### Fields of a Rule

- **Source address:** The IP address of the machine that would originate the traffic.
- **Destination address:** The IP address of the machine that would receive the data.
- **Port:** The port number for the traffic.
- **Protocol:** The protocol that would be used during the communication.
- **Action:** The action that would be taken upon identifying traffic of this particular nature.
- **Direction:** Whether the rule applies to incoming or outgoing traffic.

### Types of Actions

#### Allow

| Action | Source | Destination | Protocol | Port | Direction |
| ------ | ------ | ----------- | -------- | ---- | --------- |
| Allow | 192.168.1.0/24 | Any | tcp | 80 | Outbound |

#### Deny

| Action | Source | Destination | Protocol | Port | Direction |
| ------ | ------ | ----------- | -------- | ---- | --------- |
| Deny | Any | 192.168.1.0/24 | tcp | 22 | Inbound |

#### Forward

| Action | Source | Destination | Protocol | Port | Direction |
| ------ | ------ | ----------- | -------- | ---- | --------- |
| Forward | Any | 192.168.1.8 | tcp | 80 | Inbound |

### Directionality of Rules

- **Inbound rules** are applied to incoming traffic. The example in the notes is HTTP traffic on port 80 to a web server.
- **Outbound rules** apply to outgoing traffic. The example in the notes is outgoing SMTP traffic.
- **Forward rules** forward incoming traffic to a web server.

## Key Takeaways

- A rule has a source, destination, port, protocol, action, and direction.
- The action can be Allow, Deny, or Forward.
- Direction decides whether a rule applies to incoming or outgoing traffic.
