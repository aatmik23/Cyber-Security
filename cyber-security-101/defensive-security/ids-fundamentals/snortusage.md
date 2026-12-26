# Snort Usage

## Objective

To find the Snort configuration and rule files, write a local rule, and test Snort against live loopback traffic and a PCAP file.

## Tools Used

- Snort, with its configuration file `snort.lua`.
- `nano`, to edit the local rules file.

## What I Did

1. I located the Snort directory. Snort commonly uses `/usr/local/etc/snort`, while this machine uses `/etc/snort`.
2. I identified the key file. The key file for Snort is its configuration file `snort.lua`. In it, you can specify which rule files to enable, which network range to monitor, and other settings.
3. I noted that the rule files are stored in the `rules` folder. The `ls` command can list all the files and folders present in Snort's main directory.
4. I noted how a configuration is loaded. You load a configuration by passing its path to the `-c` flag.
5. I studied the rule format.

![Snort rule format](../../assets/Pasted%20image%2020260811234751.png)

*Figure: A Snort rule labelled by parts: action alert, protocol icmp, source IP any, source port any, destination IP $HOME_NET, destination port any, and rule metadata with msg "Ping Detected", sid 10001, and rev 1.*

6. I studied the rule metadata. Every rule has some metadata. It is defined at the end of the rule in parentheses. Its components are:
   - **Message (msg):** The message displayed when the rule triggers. It should indicate the type of activity detected. In this case, "Ping Detected" was used.
   - **Signature ID (sid):** The unique identifier that differentiates a rule from others. In the diagram, the sid is set to "10001".
   - **Rule revision (rev):** The rule's revision number. Every time the rule is modified, its revision number is incremented. This helps in tracking changes to any rule.
7. I opened the local rules file for editing.

```shell-session
ubuntu@tryhackme:~$ sudo nano /etc/snort/rules/local.rules
```

![Local Snort rules in nano](../../assets/Pasted%20image%2020260811235055.png)

*Figure: The local.rules file in nano. It contains an ICMP ping rule, a TCP rule for SSH on port 22, and a loopback ping rule for 127.0.0.1.*

8. I tested the rules on the loopback interface.

```shell-session
ubuntu@tryhackme:~$ sudo snort -q -l /var/log/snort -i lo -A alert_fast -c /etc/snort/snort.lua
```

![Snort alerts on loopback](../../assets/Pasted%20image%2020260811235525.png)

*Figure: Snort running on the loopback interface. It generates repeated "Ping Detected" and "Loopback Ping Detected" alerts for ICMP traffic from 127.0.0.1 to 127.0.0.1.*

9. I also noted the command to test Snort against a PCAP file.

```shell-session
sudo snort -q -l /var/log/snort -r Task.pcap -A alert_fast -c /etc/snort/snort.lua
```

**Note:** Replace `Task.pcap` with the path to your file for analysis.

## Findings

- On this machine, Snort uses `/etc/snort`. The configuration file is `snort.lua`, and rules are stored in the `rules` folder.
- The local rules file contained three rules: an ICMP ping rule, a TCP rule for SSH connection detection on port 22, and a loopback ping rule for 127.0.0.1.
- When Snort ran on the loopback interface, it generated "Ping Detected" and "Loopback Ping Detected" alerts. The alerts were for ICMP traffic from 127.0.0.1 to 127.0.0.1.

## What I Learned

- The `-c` flag loads a Snort configuration file.
- A rule has an action, protocol, source IP and port, destination IP and port, and metadata.
- The metadata holds the message, signature ID, and revision.
- Snort can test rules on a live interface with `-i`, or on a PCAP file with `-r`.

## Conclusion

I found the Snort configuration and rules, wrote local rules for ping and SSH traffic, and confirmed that Snort generated alerts on loopback traffic.
