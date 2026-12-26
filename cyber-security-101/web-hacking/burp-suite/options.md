# Burp Suite Options

## Overview

Burp Suite settings are split into global (User) settings and project settings. The screenshot shows the Settings screen open at the Proxy section.

![](../../assets/Pasted%20image%2020260819202625.png)
*Figure: Burp Settings showing the Proxy listeners table and the request interception rules.*

## Key Concepts

- **Global settings:** These affect the whole Burp Suite installation. They are applied every time the application starts and form the baseline configuration.
- **Project settings:** These apply only to the current project and session. Burp Suite Community Edition does not support saving projects, so project-specific options are lost when Burp is closed.
- **Proxy listeners:** The settings screen shows the listener that receives incoming HTTP requests from the browser, running on interface `127.0.0.1:8080`. The browser must be configured to use this listener.
- **Request interception rules:** Rules below the listener control which requests are held for viewing and editing. In the screenshot, interception applies when the request method is not in a list of static file types, and when the URL is in target scope.

## Key Takeaways

- User settings persist. Project settings do not persist in Community Edition.
- The proxy listener address is what the browser must point to.
- Interception rules decide which requests stop in the Proxy tab.
