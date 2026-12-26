# Managing Users in Active Directory

## Objective

Organise users in the lab domain, handle accidental deletion protection, delegate password reset rights, and reset a user's password with PowerShell.

## Tools Used

- Active Directory Users and Computers
- Remote Desktop (`mstsc`)
- PowerShell (Active Directory module)

## What I Did

1. I checked the current AD structure. The THM OU contained department OUs for IT, Management, Marketing, Research and Development, Sales, and Students.

![Department OUs in the current AD structure](../assets/Pasted%20image%2020260731223655.png)

*Figure: The department OUs in the current Active Directory structure.*

2. I reviewed the goal structure. Daniel, the General Manager, is in Management. Mark, the Marketing Specialist, is in Marketing. Sophie, the Sales Director, and Thomas, the Sales Rep., are in Sales. Phillip in IT Support, Mary the Server Admin, and Claire the Domain Admin are in IT.

![Goal organisation structure for the lab users](../assets/Pasted%20image%2020260731223707.png)

*Figure: The goal structure, showing each user, their role, and their department.*

3. When I tried to delete an object, Active Directory refused. The error said I did not have sufficient privileges to delete the object, or the object was protected from accidental deletion.

![Error when deleting a protected AD object](../assets/Pasted%20image%2020260731223731.png)

*Figure: The error shown when deleting an object that is protected from accidental deletion.*

4. To change this, I enabled Advanced Features from the View menu. Then I opened the THM OU properties, went to the Object tab, and unchecked **Protect object from accidental deletion**.

![Protect object from accidental deletion unchecked](../assets/Pasted%20image%2020260731223955.png)

*Figure: The THM OU Object tab with "Protect object from accidental deletion" unchecked.*

5. I then set up **delegation**. Delegation gives specific users some control over some OUs. It grants users specific privileges to perform advanced tasks on OUs without needing a Domain Administrator to step in. In the delegation wizard, I selected Phillip (`phillip@thm.local`) from the `thm.local` domain.

![Selecting Phillip in the delegation wizard](../assets/Pasted%20image%2020260731235519.png)

*Figure: Selecting Phillip as the user to receive delegated control.*

6. I chose the task to delegate: **Reset user passwords and force password change at next logon**.

![Delegating password reset rights](../assets/Pasted%20image%2020260731235544.png)

*Figure: The delegation wizard with "Reset user passwords and force password change at next logon" selected.*

7. I connected to the lab machine with Remote Desktop. The instructions gave the command `mstsc /v:10.49.175.97` and said to enter the username in the format `THM\phillip`.

![Remote Desktop connection instructions](../assets/Pasted%20image%2020260801003319.png)

*Figure: The Remote Desktop instructions, showing the mstsc command and the THM\phillip username format.*

8. I ran the Remote Desktop command from the terminal:

```text
mstsc /v:10.49.175.97
```

![Running mstsc to connect to the lab machine](../assets/Pasted%20image%2020260801010615.png)

*Figure: Running the mstsc command to connect to the lab machine.*

9. As Phillip, I reset Sophie's password with PowerShell:

```shell-session
PS C:\Users\phillip> Set-ADAccountPassword sophie -Reset -NewPassword (Read-Host -AsSecureString -Prompt 'New Password') -Verbose

New Password: *********

VERBOSE: Performing the operation "Set-ADAccountPassword" on target "CN=Sophie,OU=Sales,OU=THM,DC=thm,DC=local".
```

10. Sophie should not keep using a password that we know. So I forced a password change at her next logon:

```shell-session
PS C:\Users\phillip> Set-ADUser -ChangePasswordAtLogon $true -Identity sophie -Verbose

VERBOSE: Performing the operation "Set" on target "CN=Sophie,OU=Sales,OU=THM,DC=thm,DC=local".
```

## Findings

- OUs are protected from accidental deletion by default. The protection must be removed before the object can be deleted.
- Delegation gave Phillip password reset rights without Domain Administrator privileges.
- The verbose output confirmed each PowerShell operation and its target object.

## What I Learned

- Advanced Features must be enabled to see the Object tab and change deletion protection.
- Delegation follows least privilege. A user gets only the specific task they need.
- After resetting a user's password, the user must be forced to change it at next logon.

## Conclusion

I organised the lab users, removed accidental deletion protection, delegated password reset rights to Phillip, and reset Sophie's password with a forced change at logon.
