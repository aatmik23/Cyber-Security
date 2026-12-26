# Active Directory Basics

## Overview

Active Directory Domain Services (AD DS) is a catalogue. It holds information about all of the objects that exist on the network.

Users are one type of object. They are known as **security principals**.

## Key Concepts

### Users

Users can represent two types of entities:

- **People:** users generally represent persons in the organisation who need to access the network, such as employees.
- **Services:** users can also be defined for services, such as MSSQL. Every service requires a user to run. Service users are different from regular users because they only have the privileges needed to run their specific service.

### Machines

Machines are also security principals. Each machine is assigned an account, just like a regular user. This account has somewhat limited rights within the domain.

The machine account name is the computer's name followed by a dollar sign. For example, a machine named `DC01` has a machine account called `DC01$`.

### Security Groups

Security groups assign access rights to files or other resources to entire groups instead of single users. Security groups are also security principals, so they can have privileges over resources on the network.

| Security Group | Description |
| --- | --- |
| Domain Admins | Users of this group have administrative privileges over the entire domain. By default, they can administer any computer on the domain, including the DCs. |
| Server Operators | Users in this group can administer Domain Controllers. They cannot change any administrative group memberships. |
| Backup Operators | Users in this group are allowed to access any file, ignoring its permissions. They are used to perform backups of data on computers. |
| Account Operators | Users in this group can create or modify other accounts in the domain. |
| Domain Users | Includes all existing user accounts in the domain. |
| Domain Computers | Includes all existing computers in the domain. |
| Domain Controllers | Includes all existing DCs on the domain. |

### Organisational Units (OUs)

Organisational Units make it easier to manage large organisations. An OU is a special container designed for administration.

Advantages of OUs:

- They can contain users, computers, groups, and even other OUs.
- Group Policies (GPOs) can be applied to them.
- Administrative control can be delegated over them.

For example, if the IT department has 50 computers, settings can be applied to all IT computers at once instead of configuring each one individually.

```text
Windows Domain
        │
        ▼
Domain Controller (Server)
        │
        ▼
Active Directory
        │
        ├── OU: HR
        │      ├── Users
        │      └── Computers
        │
        ├── OU: IT
        │      ├── Users
        │      └── Computers
        │
        └── OU: Sales
               ├── Users
               └── Computers
```

In the lab domain, the THM OU contained department OUs for IT, Management, Marketing, Research and Development, Sales, and Students.

![Department OUs inside the THM OU](../assets/Pasted%20image%2020260731221639.png)

*Figure: Active Directory Users and Computers showing the department OUs under THM, with the default containers on the left.*

### Default Containers

Active Directory creates some containers by default:

- **Builtin:** contains default groups available to any Windows host.
- **Computers:** any machine joining the network is put here by default. Machines can be moved if needed.
- **Domain Controllers:** contains the DCs in the network by default.
- **Users:** default users and groups that apply to a domain-wide context.
- **Managed Service Accounts:** holds accounts used by services in the Windows domain.

### OU or Security Group?

OUs and security groups are often confused, but they do different jobs. An OU organises objects, like a folder. A security group assigns permissions, like a team or membership list. OUs are used for Group Policy and delegated administration, not for permissions. Security groups are used for permissions, not for Group Policy or delegated administration.

![Key differences between an OU and a security group](../assets/Pasted%20image%2020260731222850.png)

*Figure: Key differences between an Organisational Unit and a security group.*

## Key Takeaways

- AD DS is the catalogue of objects on the network.
- Users, machines, and security groups are security principals.
- A machine account name ends with a dollar sign, such as `DC01$`.
- OUs organise objects and receive Group Policies. Security groups assign permissions.
