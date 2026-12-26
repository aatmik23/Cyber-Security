# SFTP and FTPS

## Overview

SFTP is the SSH File Transfer Protocol. It is used to download and upload files over SSH. FTPS adds encryption to FTP, which creates a firewall problem because FTP uses two connections.

## Key Concepts

### SFTP

Connect with:

```shell-session
sftp username@hostname
```

- `get filename` downloads a file.
- `put filename` uploads a file.

### FTPS and Firewalls

Remember that FTP uses **two connections**: a control connection and a data connection.

```text
Control
Client ----------> Server
        Port 21

Data
Client <---------> Server
```

When FTPS encrypts everything, the firewall cannot inspect the FTP commands that tell it which data port will be used. As a result:

- Extra ports must often be opened.
- Firewall configuration becomes more complicated.

### Port Reference

| Port | Protocol |
| --- | --- |
| **21** | FTP |
| **22** | SSH / SFTP |
| **23** | **Telnet** |
| **25** | SMTP |
| **53** | DNS |
| **80** | HTTP |
| **110** | POP3 |
| **143** | IMAP |
| **443** | HTTPS |
| **465** | SMTPS |
| **587** | SMTP Submission (STARTTLS) |
| **993** | IMAPS |
| **995** | POP3S |

## Key Takeaways

- SFTP runs over SSH on port 22 and uses `get` and `put` to move files.
- FTPS encryption hides the FTP control commands from the firewall, so extra data ports must often be opened.
