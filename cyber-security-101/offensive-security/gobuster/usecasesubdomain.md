# Gobuster Use Case: Subdomain Enumeration

## Objective

Use Gobuster `dns` mode to enumerate subdomains of a domain with a wordlist.

## Tools Used

- Gobuster v3.6
- Wordlist: `/usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt`

## What I Did

1. I ran a DNS enumeration against `offensivetools.thm`:

```bash
gobuster dns -d offensivetools.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt
```

Gobuster used 10 threads and a 1s timeout. It reported that it was unable to validate the base domain. It still found `www.offensivetools.thm`.

![Gobuster DNS enumeration starting](../../assets/Pasted%20image%2020260820195553.png)

*Figure: Gobuster DNS enumeration of offensivetools.thm, finding www.offensivetools.thm.*

2. I waited for the scan to finish. It found `www.offensivetools.thm`, `WWW.offensivetools.thm`, and `primary.offensivetools.thm`.

![Subdomain enumeration results](../../assets/Pasted%20image%2020260820195619.png)

*Figure: Finished DNS scan showing www, WWW, and primary subdomains found.*

## Findings

- Three subdomains were found: `www`, `WWW`, and `primary`.
- Gobuster could not validate the base domain, but the scan still produced results.

## What I Learned

- The `dns` mode takes a domain with `-d` and a wordlist with `-w`.
- A warning about the base domain does not always stop the scan.

## Conclusion

DNS enumeration quickly listed the subdomains of the target. The `primary` subdomain is a useful next target for further enumeration.
