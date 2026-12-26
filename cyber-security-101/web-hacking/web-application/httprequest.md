# HTTP Requests

## Overview

An HTTP request is sent by the client to the server. Its first line contains the method, the path and the HTTP version. Headers follow below it.

![](../../assets/Pasted%20image%2020260817221118.png)
*Figure: Anatomy of an HTTP request — method (GET), path (/user/login.html), version (HTTP/1.1), and headers with their values.*

In the diagram, the request line is `GET /user/login.html HTTP/1.1`. The headers are `Host: tryhackme.com`, `User-Agent: Mozilla/5.0`, `Accept: */*`, `Accept-Language: en-US,en;q=0.5` and `Connection: keep-alive`.

## Key Concepts

### HTTP versions

The HTTP version shows the protocol version used between client and server:

- **HTTP/0.9** (1991): The first version. It only supported GET requests.
- **HTTP/1.0** (1996): Added headers and better support for different content types, improving caching.
- **HTTP/1.1** (1997): Brought persistent connections, chunked transfer encoding and better caching. It is still widely used today.
- **HTTP/2** (2015): Introduced multiplexing, header compression and prioritisation for faster performance.
- **HTTP/3** (2022): Built on HTTP/2, but uses QUIC for quicker and more secure connections.

HTTP/2 and HTTP/3 offer better speed and security. Many systems still use HTTP/1.1 because it is well supported and works with most existing setups. Upgrading can still give significant performance and security improvements as more systems adopt the newer versions.

### Common request headers

| Request Header | Example | Description |
| --- | --- | --- |
| Host | `Host: tryhackme.com` | Specifies the name of the web server the request is for. |
| User-Agent | `User-Agent: Mozilla/5.0` | Shares information about the web browser the request is coming from. |
| Referer | `Referer: https://www.google.com/` | Indicates the URL the request came from. |
| Cookie | `Cookie: user_type=student; room=introtowebapplication; room_status=in_progress` | Holds information the web server previously asked the browser to store. |
| Content-Type | `Content-Type: application/json` | Describes what type or format of data is in the request. |

## Key Takeaways

- The request line is method, path and version.
- Headers add context such as the host, browser, cookies and body format.
- HTTP/1.1 is still common, while HTTP/2 and HTTP/3 are faster and more secure.
