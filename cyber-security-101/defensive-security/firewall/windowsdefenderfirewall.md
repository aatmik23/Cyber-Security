# Windows Defender Firewall

## Objective

To open Windows Defender Firewall, understand its network profiles, and create custom rules.

## Tools Used

- Windows Defender Firewall.
- Windows Defender Firewall with Advanced Security.

## What I Did

1. I searched for Windows Defender Firewall and opened its home page.

![Windows Defender Firewall home page](../../assets/Pasted%20image%2020260810220658.png)

*Figure: The Windows Defender Firewall home page. Private networks show Not connected. Guest or public networks show Connected, the firewall state is On, and incoming connections to apps not on the allowed list are blocked.*

2. I studied the network profiles. Windows Firewall determines your network based on NLA (Network Location Awareness) and applies firewall settings.
   - **Private network:** Used when connected to a home network.
   - **Guest or public network:** Used when connected to a cafe. It blocks incoming traffic and allows outgoing traffic.

![Windows Defender Firewall options](../../assets/Pasted%20image%2020260810221113.png)

*Figure: The Control Panel page for Windows Defender Firewall, highlighting: 1) Allow an app or feature through Windows Defender Firewall, 2) Turn Windows Defender Firewall on or off, and 3) Restore defaults.*

3. I set a target for a custom rule: block all outgoing traffic on port 80 (HTTP) and port 443 (HTTPS).
4. I opened Windows Defender Firewall with Advanced Security. The overview showed the Domain Profile, and the Private Profile as active. In both, the firewall is on, inbound connections that do not match a rule are blocked, and outbound connections that do not match a rule are allowed.

![Advanced Security overview](../../assets/Pasted%20image%2020260810222923.png)

*Figure: Windows Defender Firewall with Advanced Security, showing Inbound Rules, Outbound Rules, Connection Security Rules, and Monitoring. The Domain Profile and the active Private Profile both block unmatched inbound connections and allow unmatched outbound connections.*

5. I went to Outbound Rules and selected **New Rule...**.

![New outbound rule option](../../assets/Pasted%20image%2020260810222952.png)

*Figure: The Actions pane for Outbound Rules, with New Rule... highlighted.*

6. In the Protocol and Ports step, I set the protocol type to TCP. I set the local port to All Ports. I set the remote port to Specific Ports and entered `80, 443`.

![Protocol and Ports step](../../assets/Pasted%20image%2020260810223145.png)

*Figure: The Protocol and Ports step: TCP, local port All Ports, remote port Specific Ports set to 80, 443.*

7. In the Action step, I selected **Block the connection**.

![Action step](../../assets/Pasted%20image%2020260810223259.png)

*Figure: The Action step, with Block the connection selected instead of Allow the connection.*

8. I checked the outbound rules list. The new rule appeared at the top with the name `httpsblocked`.

![httpsblocked rule in the list](../../assets/Pasted%20image%2020260810223355.png)

*Figure: The outbound rules list, with the httpsblocked rule at the top.*

9. I then worked on an allowed SSH connection. The rule shown is named `Infra team`.

![Infra team rule](../../assets/Pasted%20image%2020260810224017.png)

*Figure: The Infra team rule selected in the rules list.*

![SSH rule details](../../assets/Pasted%20image%2020260810224025.png)

*Figure: Rule details showing 192.168.13.7, TCP, port 22, and Any.*

## Findings

- On the home page, Private networks showed "Not connected" and Guest or public networks showed "Connected".
- For the guest or public network, the firewall state was On. Incoming connections to apps not on the list of allowed apps were blocked.
- The custom outbound rule blocked TCP traffic to remote ports 80 and 443. It was saved as `httpsblocked`.
- The SSH rule `Infra team` is shown with 192.168.13.7, TCP, and port 22.

## What I Learned

- Windows Firewall applies settings based on the network profile.
- A private profile is for a home network. A guest or public profile is for places like a cafe.
- Custom rules are created from Advanced Security, under Inbound Rules or Outbound Rules.
- A rule is built in steps: Rule Type, Program, Protocol and Ports, Scope, Action, Profile, and Name.

## Conclusion

I opened Windows Defender Firewall, checked the network profiles, created an outbound rule to block ports 80 and 443, and checked an allowed SSH rule on port 22.
