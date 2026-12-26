# System Information

## Overview

The **System Information** (`msinfo32`) tool is available through the System Configuration panel. It gathers information about your computer and displays a comprehensive view of your hardware, system components, and software environment. You can use it to diagnose computer issues.

## Key Concepts

**System Summary** is divided into three sections:

- **Hardware Resources**
- **Components**
- **Software Environment**

In the screenshot, System Summary shows the OS name and version (10.0.17763), the system name `THM-WINFUN2`, the manufacturer Amazon EC2, the model t3.medium, and the system type x64-based PC.

![System Information showing System Summary details](../assets/Pasted%20image%2020260731173605.png)

*Figure: System Information's System Summary for `THM-WINFUN2`, an Amazon EC2 t3.medium x64-based PC.*

In **Components**, you can see specific information about the hardware devices installed on the computer.

In the **Software Environment** section, you can see information about software baked into the operating system and software you have installed. Other details are visible here as well, such as the **Environment Variables** and **Network Connections**.

### Environment Variables

Environment variables store information about the operating system environment. This includes the operating system path, the number of processors used by the operating system, and the location of temporary folders. For example, the `WINDIR` environment variable contains the location of the Windows installation directory.

Environment Variables can be opened from:

```text
Control Panel > System and Security > System > Advanced system settings > Environment Variables
```

or:

```text
Settings > System > About > System info > Advanced system settings > Environment Variables
```

## Practical Steps / Commands

Run System Information with:

```text
msinfo32
```

## Key Takeaways

- `msinfo32` gives a full view of hardware, components, and software.
- System Summary is split into Hardware Resources, Components, and Software Environment.
- Environment variables store details such as the Windows installation path (`WINDIR`).
