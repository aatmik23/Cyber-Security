# Pyramid of Pain: Domain Names

## Objective

Understand the domain name level of the Pyramid of Pain. Learn about lookalike domains and Punycode, and find suspicious domains in a sandbox analysis with ANY.RUN.

## Tools Used

- ANY.RUN sandbox (HTTP Requests, Connections and DNS Requests tabs)
- TinyURL preview

## Key Concepts

### Lookalike Domains

Attackers register domains that look like legitimate ones:

```
paypal.com        ← legitimate
раypal.com        ← may look similar, but uses Cyrillic characters
```

The second domain looks the same to the eye, but some letters are Cyrillic, not Latin. It is a different domain.

### Punycode

**Punycode** is an encoding system that converts Unicode characters (such as `é`, `中`, `а`) into a form made only from ASCII characters, so they can be used in domain names.

For example:

```
Unicode:  café.com
Punycode: xn--caf-dma.com
```

The `xn--` prefix usually indicates that the domain label is encoded using Punycode.

### Checking Domains in ANY.RUN

- **HTTP Requests:** Shows the HTTP requests made by the sample, with the process, URL and content.
- **Connections:** Shows communications made since the detonation of the sample. This is useful to see if a process communicates with another host, for example traffic uploading or downloading files over HTTP.
- **DNS Requests:** Shows the DNS requests made since the detonation of the sample. Malware often makes DNS requests to check for internet connectivity. If it cannot reach the internet or call home, it is probably being sandboxed or is useless.

## What I Did

1. Checked the HTTP Requests tab in ANY.RUN.
2. Reviewed the Connections and DNS Requests tabs.
3. Found the first suspicious domain request in the practical.
4. Checked where a shortened URL redirects using TinyURL preview.

## Findings

The HTTP Requests tab showed requests from processes such as `chrome.exe` and `svchost.exe`, with URLs, response codes and content sizes.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828220138.png)
*Figure: ANY.RUN HTTP Requests tab showing process, URL and content for each request.*

The Connections tab shows any communications made since the detonation of the sample.

![illustrating the connections in the anyrun view](https://assets.tryhackme.com/additional/pyramidofpain/t4/connections.png)
*Figure: ANY.RUN Connections tab showing communications since detonation.*

The DNS Requests tab shows the DNS requests made since the detonation of the sample.

![illustrating the DNS requests in the anyrun view](https://assets.tryhackme.com/additional/pyramidofpain/t4/dnsrequests.png)
*Figure: ANY.RUN DNS Requests tab showing DNS requests since detonation.*

In the practical, the first suspicious domain request was **craftingalegacy.com**, resolving to 50.87.136.52. Other DNS requests included `g2mediainc.com`, `brinkdoepke.eu` and `vipcarrental.ae`.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828220529.png)
*Figure: DNS Requests in ANY.RUN. The first suspicious domain is craftingalegacy.com.*

A shortened URL, `https://tinyurl.com/bw7t8p4u`, redirects through `redirect.viglink.com` to tryhackme.com. Checking the redirect first shows the real destination without visiting it directly.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828222455.png)
*Figure: TinyURL preview showing where the shortened URL redirects.*

## What I Learned

- Lookalike domains can use characters from other alphabets. Punycode with the `xn--` prefix reveals encoded domains.
- ANY.RUN separates HTTP requests, connections and DNS requests, which makes suspicious domains easy to spot.
- URL preview tools show the real destination of a shortened link safely.

## Conclusion

At the domain level, defenders can block suspicious domains such as `craftingalegacy.com`. Changing domains costs the attacker more effort than changing a hash or an IP address.
