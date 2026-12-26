# Managing Computers in Active Directory

## Objective

Organise domain computers by their use, so that Group Policies can be managed separately for workstations and servers.

Machines that join a domain, except for the DCs, are put in the container called "Computers". Devices should be segregated according to their use.

## Tools Used

- Active Directory Users and Computers

## What I Did

1. I reviewed the three device types in the domain:
   - **Workstations:** a workstation is a high-performance computer designed for professional or technical work that requires more computing power, reliability, and expandability than a typical personal computer. A standard user workstation is intended for everyday, non-administrative tasks. It should never have a privileged user signed into it. Malware on the workstation could steal their credentials. An attacker could use those credentials to compromise the entire network. It also greatly increases the risk of privilege escalation.
   - **Servers:** servers are generally used to provide services to users or other servers.
   - **Domain Controllers:** Domain Controllers allow you to manage the Active Directory domain. They are the most sensitive devices within the network, because they contain hashed passwords for all user accounts within the environment.
2. I created two more OUs in the `thm.local` domain: **Workstations** and **Servers**.

![Workstations and Servers OUs created](../assets/Pasted%20image%2020260801122036.png)

*Figure: The new Workstations and Servers OUs in Active Directory Users and Computers.*

3. I moved the computers into the Workstations OU. The OU contained the laptops and PCs, including LPT-PHILLIP, LPT-SOPHIE, LPT-THOMAS, PC-CLAIRE, PC-DANIEL, PC-MARK, and PC-MARY. Servers are moved to the Servers OU in the same way, so Group Policies can be managed for each group.

![Computers moved into the Workstations OU](../assets/Pasted%20image%2020260801122206.png)

*Figure: The Workstations OU containing the domain laptops and PCs.*

## Findings

- New domain machines land in the Computers container by default, so they must be moved to be managed properly.
- Workstations, servers, and Domain Controllers have very different risk levels.
- Privileged users should never sign in to a standard user workstation.

## What I Learned

- Segregating devices by use makes Group Policy management possible.
- Domain Controllers are the most sensitive devices because they hold hashed passwords for all accounts.
- Keeping privileged credentials off workstations reduces the risk of credential theft and privilege escalation.

## Conclusion

I created Workstations and Servers OUs and moved the computers into place. This structure allows different policies to be applied to each type of device.
