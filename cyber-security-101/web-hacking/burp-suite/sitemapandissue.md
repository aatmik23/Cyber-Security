# Site Map, Issue Definitions and Scope

## Overview

The Target tab organises what Burp has seen. It contains the site map, the scope settings and the issue definitions.

## Key Concepts

- **Site map:** This sub-tab maps the target web application in a tree structure. Every page visited while the proxy is active appears in the site map.

![](../../assets/Pasted%20image%2020260819210320.png)
*Figure: The Target site map for 10.48.158.234, showing paths such as /about, /assets, /contact, /privacy, /products and /ticket, with the selected request below.*

- **Issue definitions:** This section lists web vulnerabilities with descriptions and references. It is useful when writing reports or when describing a vulnerability found during manual testing.
- **Scope settings:** Scope tells Burp which hosts matter. For example, while testing `http://example.com`, the browser may also send requests to `google.com`, `facebook.com` and `analytics.com`. Setting the scope to `example.com` tells Burp that only that host is the target.

## Key Takeaways

- The site map is built from browsing through the proxy.
- Issue definitions are a built-in reference for reporting.
- Scope separates the target from background traffic to other sites.
