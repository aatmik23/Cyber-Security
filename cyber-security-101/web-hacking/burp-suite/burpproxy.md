# Burp Proxy

## Overview

The Burp Proxy sits between the browser and the target server. Requests sent through it can be intercepted, viewed, edited and then forwarded or dropped.

## Key Concepts

- **Intercepting requests:** When Intercept is on, requests are held before they reach the server. They appear in the Proxy tab, where they can be forwarded, dropped, edited, or sent to other Burp modules. Clicking **Intercept is on** turns interception off and lets requests pass through without stopping.
- **Taking control:** Interception gives the tester full control over web traffic. This makes it very useful for testing web applications.
- **Capture and logging:** Burp captures and logs requests that pass through the proxy by default, even when interception is off. The log helps with later analysis.
- **WebSocket support:** Burp also captures and logs WebSocket communication.
- **Logs and history:** Captured requests can be reviewed in the **HTTP history** and **WebSockets history** sub-tabs. From there, a request can be sent to other Burp modules.

![](https://cdn-images.tryhackme.com/user-uploads/5d9e176315f8850e719252ed/room-content/8d5388b41dc847d2af38acf7ef4b116c.png)
*Figure: The Proxy HTTP history view, listing captured requests (TryHackMe room image).*

- **Response interception:** By default, the proxy does not intercept server responses. Responses are intercepted only when requested for a single request, or when the "Intercept responses based on the following rules" option and its rules are enabled.

![](https://cdn-images.tryhackme.com/user-uploads/5d9e176315f8850e719252ed/room-content/e24fd91064186b78014d6afd773d60f3.png)
*Figure: Proxy settings for response interception rules (TryHackMe room image).*

- **Match and Replace:** This section in **Proxy settings** uses regular expressions (regex) to modify requests and responses as they pass through. For example, it can change the User-Agent or manipulate cookies automatically.

## Key Takeaways

- Intercept holds a request so it can be edited before it reaches the server.
- Traffic is still logged when interception is off.
- History tabs are the place to review past requests and send them to other tools.
- Response interception and Match and Replace are optional, rule-based features.
