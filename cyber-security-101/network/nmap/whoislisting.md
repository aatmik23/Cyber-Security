# Nmap Port Scanning: Who Is Listening

## Objective

To find which TCP and UDP ports a target is listening on, using connect, SYN, and UDP scans, and to limit the ports scanned.

## Tools Used

- Nmap
- Telnet
- Wireshark

## What I Did

1. Noted that services listen for TCP and UDP requests. Web servers usually listen on TCP ports 80 and 443, and DNS servers typically listen on UDP (and TCP) port 53.
2. Noted that Telnet can connect to any open TCP port on a device if the firewall does not block it, because the `telnet` command is simply a **TCP client**.
3. Ran a TCP connect scan with `-sT`:

![Terminal showing the Nmap TCP connect scan command](../../assets/Pasted%20image%2020260805141726.png)

*Figure: Running an Nmap TCP connect scan with `nmap -sT`.*

4. Opened the connect scan capture in Wireshark to see the packets.

![Wireshark capture of an Nmap TCP connect scan](../../assets/Pasted%20image%2020260805140619.png)

*Figure: Connect scan capture — full handshake to open port 22, then RST, ACK from closed port 23.*

5. Studied the SYN (stealth) scan, selected with the `-sS` flag. It sends a TCP SYN packet and never completes the connection, so it leaves fewer logs.
6. Opened the SYN scan capture in Wireshark.

![Wireshark capture of an Nmap SYN scan](../../assets/Pasted%20image%2020260805140814.png)

*Figure: SYN scan capture — SYN to port 22 answered by SYN, ACK, then RST; closed port 23 replies RST, ACK.*

## Findings

- In the connect scan capture, port 22 answered SYN with SYN, ACK, the scanner completed the handshake with ACK, and then closed with RST, ACK. Port 23 replied RST, ACK, so it is closed.
- In the SYN scan capture, the scanner sent SYN to port 22, received SYN, ACK, and replied RST without completing the connection. Port 23 again replied RST, ACK.
- UDP services include DNS, DHCP, NTP (Network Time Protocol), SNMP (Simple Network Management Protocol), and VoIP (Voice over IP). Use the `-sU` option to scan for UDP services:

```text
Scanner                  Server
UDP Packet -------------->
     <------------------- ICMP Destination Unreachable
                          (Port Unreachable)
```

```text
Nmap
  │
  ├── Sends UDP packet to port 53
  │
  ├── If closed:
  │      ← ICMP Port Unreachable
  ├── If open:
  │      ← UDP response (sometimes)
  └── If no response:
         open|filtered
```

- Limiting the target ports:
  - `-F` is Fast mode, which scans the 100 most common ports.
  - `-p[range]` selects ports. `-p10-1024` scans from port 10 to port 1024, while `-p-25` scans all the ports between 1 and 25.
  - `-p-` scans ports 1–65535.

| Option | Explanation |
| --- | --- |
| `-sT` | TCP connect scan – complete three-way handshake |
| `-sS` | SYN scan – only first step of the three-way handshake |
| `-sU` | UDP scan |
| `-F` | Fast mode – scans the 100 most common ports |
| `-p[range]` | Specifies a range of port numbers – `-p-` scans all the ports |

## What I Learned

- A connect scan completes the handshake. A SYN scan stops after the first step and leaves fewer logs.
- UDP scanning relies on ICMP Port Unreachable replies, and no reply means open|filtered.

## Conclusion

The captures show exactly how connect and SYN scans treat open and closed ports, and `-F` and `-p` keep scans focused on the ports that matter.
