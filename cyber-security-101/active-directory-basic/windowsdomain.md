# Windows Domain

## Overview

A **Windows domain** is a group of users and computers under the administration of a given business. The main idea behind a domain is to centralise the administration of common components of a Windows computer network in a single repository called **Active Directory (AD)**. The server that runs the Active Directory services is known as a **Domain Controller (DC)**.

```text
                  Company Network (Domain)

                 +----------------------+
                 |  Domain Controller   |
                 |      (Server)        |
                 | Runs Active Directory|
                 +----------+-----------+
                            |
         -----------------------------------------
         |                 |                     |
      Computer 1       Computer 2          Computer 3
     (Joined)         (Joined)            (Joined)
```

The Active Directory database stores objects such as users, computers, and groups:

```text
Active Directory Database

Users
------
Alice
Bob
Charlie

Computers
--------
PC-01
PC-02
PC-03

Groups
------
HR
IT
Managers
```

## Key Concepts

- **Domain Controller (DC):** a server that runs Active Directory and manages the domain.
- **Active Directory (AD):** a centralised database and directory service that stores information about users, computers, groups, and security policies.
- **Windows Domain:** a collection of computers and users managed centrally by a Domain Controller.

A domain gives two main benefits:

- **Centralised identity management:** all users across the network can be configured from Active Directory with minimum effort.
- **Managing security policies:** security policies can be configured directly from Active Directory and applied to users and computers across the network as needed.

## Key Takeaways

- A Windows domain centralises administration in Active Directory.
- The Domain Controller runs Active Directory and manages the domain.
- Users, computers, groups, and security policies are all managed from one place.
