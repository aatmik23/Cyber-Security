# Linux Firewall: iptables and UFW

## Objective

To understand the Linux firewall tools in the notes, and to practise basic UFW commands.

## Tools Used

- Netfilter, iptables, nftables, and firewalld (theory).
- UFW (Uncomplicated Firewall) on Ubuntu.

## What I Did

1. I studied Netfilter. Netfilter is a framework with core functionalities, including packet filtering, NAT, and connection tracking.
2. I studied **iptables**. It uses the Netfilter framework. It provides various functionalities to control network traffic.
3. I studied **nftables**. It is the successor to the iptables utility. It has enhanced packet filtering and NAT capabilities. It is also based on the Netfilter framework.
4. I studied **firewalld**. It works differently from the others. It comes with different pre-built network zone configurations.
5. I studied **UFW**, the Uncomplicated Firewall. It eliminates the complications of making rules in the complex syntax of iptables. It is beginner friendly.
6. I checked the UFW status. It was inactive.

```shell-session
user@ubuntu:~$ sudo ufw status
Status: inactive
```

7. I enabled UFW.

```shell-session
user@ubuntu:~$ sudo ufw enable
Firewall is active and enabled on system startup
```

8. I set the default outgoing policy to allow.

```shell-session
user@ubuntu:~$ sudo ufw default allow outgoing
Default outgoing policy changed to 'allow'
(be sure to update your rules accordingly)
```

The `default` in the command means this policy is defined as the default policy. It allows all outgoing traffic unless an outgoing traffic restriction is defined for a specific application in a separate rule. The notes also record the opposite command, `ufw default deny outgoing`.
9. I added a rule to deny port 22 over TCP.

![UFW deny rule for port 22](../../assets/Pasted%20image%2020260811003710.png)

*Figure: The command sudo ufw deny 22/tcp adds the rule, including the v6 rule.*

10. I checked the status again to see the rules.

![UFW status with rules](../../assets/Pasted%20image%2020260811003939.png)

*Figure: UFW status is active. Ports 8443/tcp, 8443/udp, 443, and 80/tcp are allowed from anywhere, and 22/tcp is denied. The same rules are listed for v6.*

11. I deleted rule number 10, which was the v6 deny rule for 22/tcp, and confirmed with `y`. I then checked the status again.

![Deleting a UFW rule](../../assets/Pasted%20image%2020260811004057.png)

*Figure: sudo ufw delete 10 deletes the v6 deny 22/tcp rule after confirmation. The status is then shown as active.*

### Additional Screenshots in the Original Note

The last five screenshots in the original note do not show UFW. They show a separate terminal session about decrypting Chrome data. They are kept here as they were, without changing their meaning. Key and password values visible in them are not copied into this text.

![Terminal showing a decrypted key](../../assets/Pasted%20image%2020260811154252.png)

*Figure: A terminal and video player screenshot showing a decrypted key obtained with a user key (SHA1).*

![SQLite query on logins table](../../assets/Pasted%20image%2020260811154555.png)

*Figure: A SQLite query selecting the hex value of password_value from the logins table.*

![chrome_decrypt.py command](../../assets/Pasted%20image%2020260811154959.png)

*Figure: A chrome_decrypt.py command using local-state, blob-hex, and key arguments, after an error saying those arguments are required.*

![chrome_decrypt.py command with Downloads path](../../assets/Pasted%20image%2020260811155508.png)

*Figure: Another chrome_decrypt.py command, this time with the Local State path under Downloads.*

![Plaintext password output](../../assets/Pasted%20image%2020260811155543.png)

*Figure: Terminal output showing that a plaintext password was recovered. The value is not copied here.*

## Findings

- UFW was inactive at first. After `sudo ufw enable`, the firewall was active and enabled on system startup.
- The default outgoing policy was changed to `allow`.
- The deny rule for 22/tcp was added, including the v6 rule.
- The status list showed ALLOW rules for 8443/tcp, 8443/udp, 443, and 80/tcp from anywhere, and a DENY rule for 22/tcp. The same set was listed for v6.
- Rule 10, the v6 deny rule for 22/tcp, was deleted after confirmation.

## What I Learned

- Netfilter is the framework behind iptables and nftables.
- nftables is the successor to iptables.
- firewalld uses pre-built network zone configurations.
- UFW makes firewall rules simpler than iptables syntax.
- UFW rules can be checked with `sudo ufw status` and deleted by rule number.

## Conclusion

UFW is a beginner-friendly way to manage Linux firewall rules. In this practice, I enabled UFW, set the default outgoing policy, added a deny rule for SSH port 22, checked the status, and deleted a rule by number.
