# SSH (Secure Shell)

## Overview

SSH is the secure way to log in to a remote system. With Telnet, anyone monitoring the network traffic can easily get hold of your login credentials. SSH protects the session with cryptography.

## Key Concepts

- **Secure authentication:** Besides password-based authentication, SSH supports public key and two-factor authentication.
- **Confidentiality:** OpenSSH provides end-to-end encryption, protecting against eavesdropping. It also notifies you of new server keys to protect against man-in-the-middle attacks.
- **Integrity:** In addition to protecting the confidentiality of the exchanged data, cryptography also protects the integrity of the traffic.
- **Tunnelling:** SSH can create a secure "tunnel" to route other protocols through SSH. This setup leads to a VPN-like connection.
- **X11 Forwarding:** If you connect to a Unix-like system with a graphical user interface, SSH allows you to use the graphical application over the network.

## Practical Steps / Commands

The `-X` option is required to support running graphical interfaces. For example:

```shell-session
ssh 192.168.124.148 -X
```

## Key Takeaways

- SSH gives secure authentication, confidentiality, and integrity in one protocol.
- It can also tunnel other protocols and forward graphical applications with `-X`.
