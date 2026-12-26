# HTTP Messages

## Overview

An HTTP message is either a request from the client or a response from the server. The screenshot shows one of each, side by side.

![](../../assets/Pasted%20image%2020260817220958.png)
*Figure: An HTTP request (left) and an HTTP response (right), each with a start line, headers and a body.*

## Key Concepts

- **Request:** The example request starts with `POST /login HTTP/1.1`. Its headers include `Host: tryhackme.com`, `Content-Type: application/x-www-form-urlencoded` and `Content-Length: 43`. The body carries the form data: `username=alexandra&password=securepassword`.
- **Response:** The example response starts with `HTTP/1.1 200 OK`. Its headers include `Content-Type: application/json`, `Content-Length: 56` and a `Date` header. The body is JSON reporting a successful login:

```json
{
  "message": "login successful",
  "status": "success"
}
```

- **Shared structure:** Both messages have a start line, then headers, then a blank line, then an optional body. `Content-Type` describes the body format and `Content-Length` gives its size.

## Key Takeaways

- A request asks the server to do something. A response reports the result.
- Headers describe the message. The body carries the data.
- Reading the start line first shows the method and path, or the status code, at a glance.
