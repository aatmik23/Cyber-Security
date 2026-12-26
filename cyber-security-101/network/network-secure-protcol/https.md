# HTTPS Connection Flow

## Objective

To study a packet capture of an HTTPS connection and identify its three stages.

## Tools Used

- Wireshark
- Capture file: `HTTPS-TryHackMe-Example.pcapng`

## What I Did

1. Opened the capture in Wireshark. It contains 1186 packets.
2. Identified stage 1: the TCP three-way handshake with the target server (packets 1–3, `SYN`, `SYN, ACK`, `ACK` to port 443).
3. Identified stage 2: the TLS session setup (packets 4–8), starting with the Client Hello with SNI `tryhackme.com`, then the Server Hello and Change Cipher Spec messages.
4. Identified stage 3: encrypted application data (packets 9 onwards), shown as TLSv1.3 Application Data.

![Wireshark capture of an HTTPS connection in three stages](../../assets/Pasted%20image%2020260804002918.png)

*Figure: HTTPS capture in three stages — 1: TCP handshake, 2: TLS handshake, 3: encrypted Application Data.*

## Findings

- An HTTPS connection is built in this order:
  1. Establish a three-way handshake with the target server.
  2. Establish a TLS session.
  3. Communicate using the HTTP protocol, for example issue HTTP requests such as `GET / HTTP/1.1`.
- In the capture, the client `192.168.124.148` connected to `172.67.27.10` on port 443.
- After the TLS handshake, the HTTP traffic is not readable. Wireshark only shows it as Application Data.

## What I Learned

- HTTPS is HTTP carried inside a TLS session, which itself runs over a TCP connection.
- The three stages are easy to spot in a capture: TCP first, TLS second, encrypted data third.

## Conclusion

The capture clearly separates the TCP handshake, the TLS handshake, and the encrypted data that follows.
