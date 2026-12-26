# Gobuster Use Case: Virtual Host Enumeration

## Objective

Use Gobuster `vhost` mode to find virtual hosts on a server. Understand how `vhost` mode differs from `dns` mode.

## Tools Used

- Gobuster v3.6
- Wordlist: `/usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt`

## What I Did

Virtual hosts are different websites on the same machine. Sometimes they look like subdomains, but do not be deceived. Virtual hosts are IP-based and run on the same server. Subdomains are set up in DNS.

The difference between `vhost` and `dns` mode is in the way Gobuster scans:

- `vhost` mode navigates to the URL created by combining the configured hostname (`-u` flag) with an entry from the wordlist.
- `dns` mode does a lookup of the fully qualified domain name (FQDN) created by combining the configured domain name (`-d` flag) with an entry from the wordlist.

The basic form is:

```bash
gobuster vhost -u "http://example.thm" -w /path/to/wordlist
```

1. I ran a virtual host scan against the target IP. I set the domain to `offensivetools.thm`, appended the domain, and excluded response lengths from 250 to 320:

```bash
gobuster vhost -u "http://10.49.157.75" --domain offensivetools.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain --exclude-length 250-320
```

![Gobuster vhost scan starting](../../assets/Pasted%20image%2020260820202916.png)

*Figure: Gobuster vhost scan of http://10.49.157.75 with the offensivetools.thm domain.*

2. I read the results. Gobuster found five virtual hosts, all with status 200: `forum`, `store`, `www`, `WWW`, and `secret`.

![Virtual host enumeration results](../../assets/Pasted%20image%2020260820202927.png)

*Figure: VHOST results showing forum, store, www, WWW, and secret virtual hosts with status 200 and their sizes.*

## Findings

- Five virtual hosts were found: `forum.offensivetools.thm`, `store.offensivetools.thm`, `www.offensivetools.thm`, `WWW.offensivetools.thm`, and `secret.offensivetools.thm`.
- Excluding common response lengths helped remove false results.

## What I Learned

- Virtual hosts are different websites on the same server. They are not the same as DNS subdomains.
- `vhost` mode sends web requests. `dns` mode does DNS lookups.
- The `--exclude-length` option filters out responses with common lengths.

## Conclusion

Virtual host enumeration found more sites than DNS enumeration alone. The `forum`, `store`, and `secret` hosts are new targets for further testing.
