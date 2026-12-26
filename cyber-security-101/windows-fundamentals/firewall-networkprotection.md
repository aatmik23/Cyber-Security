# Firewall & Network Protection

## Overview

Traffic flows into and out of devices through ports. A firewall controls what is, and more importantly is not, allowed to pass through those ports.

## Key Concepts

Windows Firewall uses three network profiles: **Domain**, **Private**, and **Public**.

- **Domain:** The domain profile applies to networks where the host system can authenticate to a domain controller.
- **Private:** The private profile is a user-assigned profile. It is used to designate private or home networks.
- **Public:** The default profile is the public profile. It is used to designate public networks, such as Wi-Fi hotspots at coffee shops and airports.

In the screenshot, the firewall is on for all three profiles, and the Public network is the active one.

![Firewall and network protection page with all profiles on](../assets/Pasted%20image%2020260731185238.png)

*Figure: Firewall & network protection shows the firewall on for Domain, Private, and Public (active) networks.*

## Key Takeaways

- The firewall controls traffic through ports.
- Domain, Private, and Public profiles apply different rules to different networks.
- Public is the default profile for untrusted networks such as coffee shop Wi-Fi.
