# Uniform Resource Locator (URL)

## Overview

A Uniform Resource Locator (URL) is a web address that lets the browser access online content, whether it is a webpage, a video, a photo or other media. It guides the browser to the right place on the internet.

![](../../assets/Pasted%20image%2020260817220935.png)
*Figure: Anatomy of a URL, labelling the scheme, user, password, host or domain, port, path, query string and fragment.*

## Key Concepts

The example URL in the diagram is built from these parts:

- **Scheme:** `http` — the protocol used to access the resource.
- **User and password:** `user:password@` — credentials placed before the host.
- **Host / domain:** `tryhackme.com` — the server that holds the resource.
- **Port:** `80` — the port on the host to connect to.
- **Path:** `/view-room` — the location of the resource on the server.
- **Query string:** `?id=1` — extra data passed to the page.
- **Fragment:** `#task3` — a specific section within the page.

A URL is made of several parts, and each part has a different role in finding the resource. Understanding how the parts fit together is important for browsing and for web testing.

## Key Takeaways

- Scheme, host and path are the core of every URL.
- Port, query string and fragment add detail about where to connect and what to show.
- Credentials can appear in a URL before the host, after the scheme.
