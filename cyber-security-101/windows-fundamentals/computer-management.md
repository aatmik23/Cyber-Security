# Computer Management

## Overview

The **Computer Management** (`compmgmt`) utility has three primary sections: **System Tools**, **Storage**, and **Services and Applications**. It is also listed in the Tools tab of the System Configuration panel.

![Computer Management showing System Tools, Storage, and Services and Applications](../assets/Pasted%20image%2020260731162505.png)

*Figure: Computer Management with System Tools expanded, showing Task Scheduler, Event Viewer, Shared Folders, Local Users and Groups, Performance, and Device Manager.*

## Key Concepts

### Task Scheduler

Task Scheduler is used to create and manage common tasks. The computer carries out these tasks automatically at the times specified. To create a task, use **Create Basic Task** under **Actions** in the right pane.

![Task Scheduler Library listing scheduled tasks and their triggers](../assets/Pasted%20image%2020260731162609.png)

*Figure: The Task Scheduler Library lists tasks with their status and triggers, such as "At system startup".*

### Event Viewer

Event Viewer allows us to view events that have occurred on the computer. It is used to diagnose problems and investigate actions executed on the system. Its sections include Custom Views, Windows Logs, Applications and Services Logs, and Subscriptions.

![Event Viewer sections in Computer Management](../assets/Pasted%20image%2020260731163005.png)

*Figure: Event Viewer expanded, showing Custom Views, Windows Logs, and Subscriptions.*

There are five event types used in event logging:

| Event Type | Description |
|---|---|
| Error | A significant problem, such as loss of data or loss of functionality. For example, if a service fails to load during startup, an Error event is logged. |
| Warning | Not necessarily significant, but may indicate a possible future problem. For example, when disk space is low, a Warning event is logged. |
| Information | Describes the successful operation of an application, driver, or service. For example, when a network driver loads successfully. |
| Success Audit | Records an audited security access attempt that is successful. For example, a user's successful attempt to log on to the system. |
| Failure Audit | Records an audited security access attempt that fails. For example, if a user tries to access a network drive and fails. |

![Table of the five event types used in event logging](../assets/Pasted%20image%2020260731163215.png)

*Figure: The five event types: Error, Warning, Information, Success Audit, and Failure Audit.*

The standard logs are visible under **Windows Logs**. The event log contains standard logs as well as custom logs:

| Log | Description |
|---|---|
| Application | Events logged by applications. For example, a database application might record a file error. The application developer decides which events to record. |
| Security | Events such as valid and invalid logon attempts, and resource use such as creating, opening, or deleting files or other objects. An administrator can start auditing to record events in the security log. |
| System | Events logged by system components, such as the failure of a driver or other system component to load during startup. |
| CustomLog | Events logged by applications that create a custom log. A custom log lets an application control the size of the log or attach ACLs for security purposes without affecting other applications. |

![Table of standard and custom event logs](../assets/Pasted%20image%2020260731163517.png)

*Figure: Standard logs (Application, Security, System) and custom logs in the event log.*

### Shared Folders and ACLs

**ACL** stands for **Access Control List**. An ACL is a set of rules that determines who or what is allowed to access a resource, and what actions they can perform.

Under **Shared Folders**, the **Shares** view lists each share name and its folder path, such as `ADMIN$` for `C:\Windows` and `C$` for `C:\`.

![Shared Folders showing share names and folder paths](../assets/Pasted%20image%2020260731163626.png)

*Figure: Shared Folders lists shares such as `ADMIN$`, `C$`, and `IPC$` with their folder paths.*

Under **Sessions**, you will see a list of users who are currently connected to the share. All the folders and files that the connected users access are listed under **Open Files**.

### Local Users and Groups

**Local Users and Groups** contains two folders: **Users** and **Groups**.

![Local Users and Groups showing Users and Groups folders](../assets/Pasted%20image%2020260731163848.png)

*Figure: Local Users and Groups contains the Users and Groups folders.*

### Device Manager

**Device Manager** allows us to view and configure the hardware. For example, we can disable hardware attached to the computer. The screenshot shows categories such as Disk drives, Display adapters, Keyboards, Monitors, Network adapters, Processors, and System devices on `THM-WINFUN2`.

![Device Manager hardware categories](../assets/Pasted%20image%2020260731164050.png)

*Figure: Device Manager lists hardware categories for `THM-WINFUN2`.*

### Storage: Disk Management

Disk Management is a system utility in Windows. It enables you to perform advanced storage tasks, such as:

- Set up a new drive.
- Extend a partition.
- Shrink a partition.
- Assign or change a drive letter (for example, `E:`).

### Services and Applications

A service is a special type of application that runs in the background. The **Services** list shows each service's name, description, status, startup type, and the account it logs on as. Startup types include **Manual**, **Automatic**, and **Disabled**.

![Services list showing status and startup type](../assets/Pasted%20image%2020260731164349.png)

*Figure: Services under Services and Applications, showing status and startup types such as Automatic, Manual, and Disabled.*

### Windows Management Instrumentation (WMI)

**Windows Management Instrumentation** (WMI) allows scripting languages (such as VBScript) to manage Microsoft Windows personal computers and servers, both locally and remotely. Its command-line interface is called Windows Management Instrumentation Command-line (WMIC).

## Key Takeaways

- Computer Management has three sections: System Tools, Storage, and Services and Applications.
- Event Viewer is used to diagnose problems and investigate actions on the system.
- The Security log records logon attempts and resource use.
- An ACL controls who can access a resource and what they can do.
- Services run in the background and start automatically, manually, or not at all (disabled).
