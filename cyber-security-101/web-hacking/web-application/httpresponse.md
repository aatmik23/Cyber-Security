# HTTP Responses

## Overview

An HTTP response is sent by the server back to the client. It starts with a status line, followed by headers and usually a body.

## Key Concepts

### Status line

The first line of every HTTP response is the **status line**. It gives three pieces of information:

1. **HTTP version:** which version of HTTP is being used.
2. **Status code:** a three-digit number showing the outcome of the request.
3. **Reason phrase:** a short message explaining the status code in plain words.

### Status code ranges

- **Informational (100–199):** The server has received part of the request and is waiting for the rest. It is a "keep going" signal.
- **Successful (200–299):** Everything worked as expected. The server processed the request and sent back the requested data.
- **Redirection (300–399):** The requested resource has moved to a different location, usually with the new URL provided.
- **Client error (400–499):** There is a problem with the request. The URL may be wrong, or required information such as authentication may be missing.
- **Server error (500–599):** The server hit an error while trying to fulfil the request. These are usually server-side issues, not the client's fault.

### Common status codes

- **100 (Continue):** The server got the first part of the request and is ready for the rest.
- **200 (OK):** The request was successful and the server is sending back the requested resource.
- **301 (Moved Permanently):** The resource has permanently moved to a new URL. Use the new URL from now on.
- **404 (Not Found):** The server could not find the resource at the given URL. Check the address.
- **500 (Internal Server Error):** Something went wrong on the server and it could not process the request.

![](../../assets/Pasted%20image%2020260817221450.png)
*Figure: Anatomy of an HTTP response — version and status code (HTTP/1.1 200 OK), headers, and a JSON body reporting a successful login.*

In the diagram, the headers are `Content-Type: application/json`, `Content-Length: 34` and `Date: Wed, 29 Aug 2024 12:00:00 GMT`. The body is:

```json
{
  "message": "Login successful!",
  "status": "success"
}
```

## Key Takeaways

- The status line gives the version, code and reason in one line.
- The first digit of the code shows the category: information, success, redirect, client error or server error.
- Headers describe the body. The body carries the actual data.
