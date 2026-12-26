# Group Policies in Active Directory

## Objective

Learn how Group Policy Objects are created, linked, and filtered, and implement two policies in the lab: block non-IT users from accessing the Control Panel, and lock workstation and server screens automatically after 5 minutes of inactivity.

**Group Policy Objects (GPOs)** are a collection of settings that can be applied to OUs. GPOs can contain policies aimed at either users or computers. This allows a baseline to be set on specific machines and identities.

## Tools Used

- Group Policy Management
- PowerShell (`gpupdate`)

## What I Did

1. I opened the Group Policy Management desktop app.

![Group Policy Management in search results](../assets/Pasted%20image%2020260801122514.png)

*Figure: Finding the Group Policy Management desktop app.*

2. I reviewed the existing GPOs in the `thm.local` domain. GPOs are created under the Group Policy Objects container, and then linked to OUs. The `Default Domain Policy` and `RDP Policy` are linked to the `thm.local` domain as a whole. The `Default Domain Controllers Policy` is linked to the `Domain Controllers` OU only. A GPO applies to the linked OU and any sub-OUs under it. For example, the `Sales` OU is still affected by the `Default Domain Policy`.

![Group Policy Management showing where GPOs are created and linked](../assets/Pasted%20image%2020260801122643.png)

*Figure: Group Policy Management — GPOs are created under Group Policy Objects and linked to the domain or OUs.*

3. I checked **Security Filtering**. Security filtering makes a GPO apply only to specific users or computers under an OU. By default, a GPO applies to the **Authenticated Users** group, which includes all users and PCs.

![Security Filtering set to Authenticated Users](../assets/Pasted%20image%2020260801123139.png)

*Figure: Security Filtering for a GPO, set to Authenticated Users by default.*

4. I viewed the settings in the Default Domain Policy. The password policy required 24 passwords remembered, a maximum password age of 42 days, a minimum password age of 1 day, and a minimum password length of 7 characters. Password complexity requirements were enabled, and storing passwords using reversible encryption was disabled. The account lockout policy was set to 0 invalid logon attempts.

![Default Domain Policy password and lockout settings](../assets/Pasted%20image%2020260801123405.png)

*Figure: The Default Domain Policy settings for password policy and account lockout.*

5. I edited the minimum password length. The setting is found at `Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Account Policies -> Password Policy`.

![Minimum password length selected in the policy editor](../assets/Pasted%20image%2020260801123547.png)

*Figure: The Password Policy list with Minimum password length selected, showing 10 characters.*

6. I defined the policy setting and set the minimum password length to 10 characters.

![Setting the minimum password length to 10](../assets/Pasted%20image%2020260801123521.png)

*Figure: Defining the minimum password length policy as 10 characters.*

7. I noted how GPOs are distributed. GPOs are distributed to the network via a network share called `SYSVOL`. The SYSVOL share points by default to the `C:\Windows\SYSVOL\sysvol\` directory on each DC. After a change to a GPO, it might take up to 2 hours for computers to catch up. To force a computer to sync its GPOs immediately, run:

```shell-session
PS C:\> gpupdate /force
```

8. I created a new GPO named **Restrict Control Panel Access**. It appeared under Group Policy Objects in the `thm.local` domain, along with the existing policies.

![Restrict Control Panel Access GPO created](../assets/Pasted%20image%2020260801125006.png)

*Figure: The new Restrict Control Panel Access GPO under Group Policy Objects.*

9. I edited the GPO. Under User Configuration, in Administrative Templates and then Control Panel, I opened the setting **Prohibit access to Control Panel and PC settings**. Its description says it disables all Control Panel programs and the PC settings app, and prevents `Control.exe` and `SystemSettings.exe` from starting.

![Prohibit access to Control Panel setting in the editor](../assets/Pasted%20image%2020260801124925.png)

*Figure: The Control Panel policy settings, with "Prohibit access to Control Panel and PC settings" selected.*

10. I set that policy to **Enabled**.

![Prohibit access to Control Panel set to Enabled](../assets/Pasted%20image%2020260801124654.png)

*Figure: The "Prohibit access to Control Panel and PC settings" policy set to Enabled.*

11. I linked the GPO by selecting it from the list of Group Policy objects in the `thm.local` domain.

![Selecting the Restrict Control Panel Access GPO to link](../assets/Pasted%20image%2020260801125149.png)

*Figure: Selecting the Restrict Control Panel Access GPO from the domain's GPO list.*

12. For the second task, I created the **Auto Lock Screen** GPO. In its editor, I went to Computer Configuration, then Policies, Windows Settings, Security Settings, Local Policies, and Security Options.

![Auto Lock Screen GPO Security Options](../assets/Pasted%20image%2020260801125541.png)

*Figure: The Auto Lock Screen GPO editor open at Security Options under Local Policies.*

13. I defined the interactive logon machine inactivity limit and set the machine to lock after 300 seconds. This is 5 minutes of inactivity.

![Machine inactivity limit set to 300 seconds](../assets/Pasted%20image%2020260801125646.png)

*Figure: The machine inactivity limit defined as 300 seconds.*

14. I linked the Auto Lock Screen GPO to the `thm.local` domain. The domain then showed the Auto Lock Screen, Default Domain Policy, and RDP policy linked to it, with all GPOs listed under Group Policy Objects.

![Auto Lock Screen GPO linked to the domain](../assets/Pasted%20image%2020260801125826.png)

*Figure: Group Policy Management showing the Auto Lock Screen GPO linked to thm.local.*

## Findings

- A GPO is created once under Group Policy Objects and then linked to a domain or OU. It also applies to sub-OUs.
- Security filtering controls which users and computers a GPO applies to. The default is Authenticated Users.
- GPOs reach computers through the SYSVOL share, and updates can take up to 2 hours unless `gpupdate /force` is run.
- The Control Panel restriction is a user policy. The auto lock screen setting is a computer policy.

## What I Learned

- Group Policy sets a baseline on machines and identities from one place.
- Password policy lives under Account Policies in the computer configuration.
- A 300-second inactivity limit locks the screen after 5 minutes, which protects sessions left exposed.

## Conclusion

I created and linked two GPOs in the lab. One restricts Control Panel access, and the other locks screens after 5 minutes of inactivity. I also learned how GPOs are filtered, distributed through SYSVOL, and forced to update.
