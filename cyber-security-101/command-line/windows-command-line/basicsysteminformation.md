# Basic System Information Commands

## Overview

Basic Command Prompt commands show environment variables, the Windows version, and detailed system information. Long output can be viewed page by page with `more`.

## Key Concepts

### `set` and the PATH Variable

`set` displays environment variables. The `PATH` variable is a list of directories where Windows looks for executable files (`.exe`, `.cmd`, `.bat`, etc.) when you type a command:

```text
PATH=C:\Windows\System32;C:\Windows;C:\Windows\System32\Wbem;...
```

### `ver`

`ver` shows the Windows version. In the screenshot, it shows Microsoft Windows [Version 10.0.20348.2655].

![ver command showing Windows version 10.0.20348.2655](../../assets/Pasted%20image%2020260801221431.png)

*Figure: `ver` shows Microsoft Windows [Version 10.0.20348.2655].*

### `systeminfo`

`systeminfo` shows detailed system information. In the screenshot, the host name is `WIN-SRV-2019`, the OS is Microsoft Windows Server 2019, the OS version is 10.0.17763 Build 17763, and the OS configuration is Standalone Server.

![systeminfo output for WIN-SRV-2019](../../assets/Pasted%20image%2020260801221515.png)

*Figure: `systeminfo` shows host name, OS name, version, manufacturer, and configuration.*

### `more`

Piping output to `more` lets you view it page after page by pressing the space bar:

![systeminfo piped to more](../../assets/Pasted%20image%2020260801221622.png)

*Figure: `systeminfo | more` displays the output one page at a time.*

### Help and Clearing the Screen

- `help` provides help information for a specific command.
- `cls` clears the Command Prompt screen.

## Practical Steps / Commands

```text
set              :: show environment variables, including PATH
ver              :: show the Windows version
systeminfo       :: show detailed system information
systeminfo | more :: view systeminfo output page by page
help             :: get help information for a command
cls              :: clear the screen
```

## Key Takeaways

- `PATH` tells Windows where to look for executable files.
- `ver` gives the Windows version quickly; `systeminfo` gives full details.
- `more` pages through long output, and `cls` clears the screen.
