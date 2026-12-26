# User Accounts and Profiles

## Overview

Windows has two types of user accounts: **Administrator** and **Standard User**. A standard user cannot perform system-level changes, such as installing programs.

## Key Concepts

### Other Users

Under **Other users**, you can add someone else to the PC.

![Other users page with Add someone else to this PC](../assets/Pasted%20image%2020260731124554.png)

*Figure: The Other users page, with the option to add someone else to this PC.*

### User Profile Folder

Each user's profile folder falls under `C:\Users`.

### Local Users and Groups

Local users and groups can be managed with `lusrmgr.msc`. The Run dialog shows the task will be created with administrative privileges.

![Run dialog opening lusrmgr.msc with administrative privileges](../assets/Pasted%20image%2020260731124843.png)

*Figure: Running `lusrmgr.msc` to open Local Users and Groups with administrative privileges.*

The groups list includes groups such as Certificate Service DCOM Access, Cryptographic Operators, Device Owners, Distributed COM Users, Event Log Readers, Guests, Hyper-V Administrators, IIS_IUSRS, Network Configuration Operators, Performance Log Users, Performance Monitor Users, and Power Users.

![List of local groups with descriptions](../assets/Pasted%20image%2020260731125012.png)

*Figure: Local groups such as Guests, Event Log Readers, Hyper-V Administrators, and Power Users.*

### Group Membership

The **Member Of** tab of a user account shows which groups the user belongs to. In the screenshot, the user is a member of **Remote Desktop Users** and **Users**.

![Member Of tab showing Remote Desktop Users and Users groups](../assets/Pasted%20image%2020260731125231.png)

*Figure: The Member Of tab shows the user belongs to Remote Desktop Users and Users.*

## Practical Steps / Commands

Open Local Users and Groups with:

```text
lusrmgr.msc
```

## Key Takeaways

- Administrator accounts can make system-level changes; standard users cannot.
- User profile folders are stored under `C:\Users`.
- `lusrmgr.msc` manages local users and groups.
- The Member Of tab shows a user's group memberships.
