# Pyramid of Pain: Network Artifacts

## Objective

Understand network artifacts in the Pyramid of Pain and extract HTTP host and User-Agent data from a packet capture with tshark.

## Tools Used

- tshark
- Packet capture file `analysis_file.pcap`

## Key Concepts

Network artifacts are in the yellow zone of the Pyramid of Pain. If you can detect and respond to the threat at this level, the attacker needs more time to go back and change tactics or modify tools. This gives you more time to respond, detect upcoming threats, or remediate existing ones.

Examples of network artifacts include C2 information and URI patterns followed by HTTP POST requests. An attacker might use a User-Agent that seems out of the ordinary. The User-Agent is defined by RFC2616 as the request-header field that identifies the client.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828225053.png)
*Figure: Notes on network artifacts, including C2 information, URI patterns and the User-Agent header.*

The packet capture shows repeated HTTP POST requests from 192.168.100.140 to different external IPs, with long random-looking URI paths. This pattern is a network artifact of C2-style communication.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828225152.png)
*Figure: Packet capture lines showing repeated HTTP POST requests with long random URI paths.*

## Practical Steps

Extract the HTTP host and User-Agent fields from the capture:

`tshark --Y http.request -T fields -e http.host -e http.user_agent -r analysis_file.pcap`

## Key Takeaways

- Network artifacts, such as URI patterns and User-Agents, are harder for attackers to change than hashes or IPs.
- tshark can pull specific fields, such as `http.host` and `http.user_agent`, straight from a pcap file.
