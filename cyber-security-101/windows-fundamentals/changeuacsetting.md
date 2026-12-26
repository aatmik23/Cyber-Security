# Change User Account Control Settings

## Overview

The **Change UAC Settings** tool is available through the **System Configuration** panel. It controls when Windows notifies the user about changes to the computer.

![Change UAC Settings selected in the Tools tab of System Configuration](../assets/Pasted%20image%2020260731162216.png)

*Figure: The Tools tab of System Configuration, with Change UAC Settings selected.*

## Key Concepts

User Account Control (UAC) helps prevent potentially harmful programs from making changes to the computer. It has four notification levels:

- **Always notify:** This is the highest security level. Windows notifies you whenever an app, or you yourself, try to make changes. The desktop dims (Secure Desktop).
- **Notify for apps:** Windows notifies you only when apps try to make changes. It does not notify you when you change Windows settings. This option is enabled by default.
- **Notify without dimming:** This is the same as "Notify for apps", but the screen does not dim.
- **Never notify:** Notifications are turned off. Windows does not warn you about any changes made by you or by apps.

## Practical Steps

1. Open System Configuration and go to the **Tools** tab.
2. Select **Change UAC Settings**.
3. Move the slider to choose when to be notified about changes to your computer.

In the screenshot below, the slider is set to the default level: "Notify me only when apps try to make changes to my computer (default)". Windows does not notify the user when they change Windows settings. This level is recommended if you use familiar apps and visit familiar websites.

![UAC notification slider set to the default level](../assets/Pasted%20image%2020260731162242.png)

*Figure: The UAC settings slider set to the default "notify only when apps try to make changes" level.*

## Key Takeaways

- UAC has four notification levels, from "Always notify" to "Never notify".
- The default level notifies only when apps try to make changes.
- "Always notify" is the highest security level and dims the desktop.
