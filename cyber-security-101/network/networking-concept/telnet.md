# Telnet

## Objective

To use Telnet, the Teletype Network protocol for remote terminal connection, to talk to three services on the target lab machine: an echo server, a daytime server, and a web server.

## Tools Used

- Telnet client

## What I Did

1. Connected to the echo server. It echoes everything you send it and listens on port 7 by default. I typed `hi` and `hey`, and the server sent the same words back.

![Telnet session with the echo server](../../assets/Pasted%20image%2020260803135026.png)

*Figure: Telnet echo server session — `hi` and `hey` are echoed back by the server.*

2. Noted the other services: the daytime server listens on port 13 by default and replies with the current day and time, and the web (HTTP) server listens on TCP port 80 by default and serves web pages. The echo and daytime servers are considered security risks and should not be run.
3. Connected to the web server on port 80 using `telnet ip portnumber`.
4. Sent `GET / HTTP/1.1` with the host header `Host: telnet.thm`. The server replied `HTTP/1.1 200 OK` with `Content-Type: text/html`, `Content-Length: 20`, and `Server: lighttpd/1.4.63`.

![Telnet session requesting a web page over HTTP](../../assets/Pasted%20image%2020260803135422.png)

*Figure: Manual HTTP request over Telnet — `GET / HTTP/1.1` with `Host: telnet.thm` returns `200 OK` from lighttpd.*

5. Requested a file directly with `GET /flag.html`. The server returned the HTML file, starting with `<!DOCTYPE html>`.

![Telnet session fetching flag.html directly](../../assets/Pasted%20image%2020260803213800.png)

*Figure: Telnet session fetching `/flag.html` directly, with the HTML response starting below the request.*

## Findings

- The general command is `telnet ip portnumber`.
- Press `CTRL` + `]` together to reach the Telnet prompt.
- In HTTP/1.1, the `Host` header tells the web server **which website you want**. In the request I used `Host: telnet.thm`, where anything goes as the host value.
- Telnet can also be used to get a file directly without adding a hostname, for example `GET /file.html HTTP/1.1`, depending on the server.

## What I Learned

- Telnet is a plain TCP client. It can talk to any service, not only a terminal.
- A web page can be fetched by typing the HTTP request by hand.

## Conclusion

I used Telnet to test the echo server and to fetch web pages from the HTTP server with manual requests.
