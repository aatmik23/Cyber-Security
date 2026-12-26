# DNS (Domain Name System)

## Overview

DNS operates at the Application Layer, Layer 7 of the ISO OSI model. It maps domain names to the records a client needs, such as an IP address or a mail server.

## Key Concepts

- **First attempt:** DNS sends the query using **UDP port 53**, because it is fast and has low overhead.
- **Fallback:** If UDP cannot handle the response or fails, DNS retries using **TCP port 53**.

### A Record (Address Record)

**Purpose:** Maps a **hostname** to an **IPv4 address**.

```text
example.com  ─────► 172.17.2.172
```

When you type `https://example.com`, your computer asks the DNS server: "What is the IPv4 address of example.com?" DNS replies with `172.17.2.172`.

### AAAA Record (Quad-A Record)

**Purpose:** Maps a hostname to an **IPv6 address**. IPv6 addresses are much longer than IPv4 addresses.

```text
example.com
      ↓
2001:db8:85a3::8a2e:370:7334
```

### CNAME Record (Canonical Name)

A CNAME record does not point to an IP address. It points **to another domain name**.

```text
www.example.com
          ↓
example.com
```

```text
www.example.com   IN   CNAME   example.com
```

### MX Record (Mail Exchange)

MX records tell the Internet which mail server receives email for a domain. For `alice@example.com`, the sender's mail server asks DNS who handles email for `example.com`. DNS replies with the MX record:

```text
example.com   IN   MX   mail.example.com
```

The sender then delivers the email to `mail.example.com`.

### Summary

| Record | Maps | Example |
| --- | --- | --- |
| **A** | Domain → IPv4 address | `example.com → 172.17.2.172` |
| **AAAA** | Domain → IPv6 address | `example.com → 2001:db8::1` |
| **CNAME** | Domain → Another domain | `www.example.com → example.com` |
| **MX** | Domain → Mail server | `example.com → mail.example.com` |

## Key Takeaways

- DNS normally uses UDP port 53 first and falls back to TCP port 53.
- A and AAAA records return IP addresses. A CNAME returns another domain name.
- An MX record tells senders which mail server accepts email for a domain.
