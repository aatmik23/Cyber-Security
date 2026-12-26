# Pyramid of Pain: Hash Values

## Objective

Understand hash values, the bottom level of the Pyramid of Pain. Compare MD5, SHA-1 and SHA-256, see how easily a hash changes, and check a malicious file hash and its connections.

## Tools Used

- PowerShell `Get-FileHash`
- VirusTotal
- Sandbox connection report

## Key Concepts

### What Is a Hash?

MD5, SHA-1 and SHA-256 are different ways of turning data into a fixed-size "fingerprint".

#### MD5

- Created by Ron Rivest in 1992.
- Produces a 128-bit hash, usually shown as 32 hexadecimal characters.
- Not secure anymore, because attackers can create collisions.

Example:

```
"hello" → 5d41402abc4b2a76b9719d911017c592
```

Do not use MD5 for security.

#### SHA-1

- Developed by the NSA in 1995.
- Produces a 160-bit hash, usually shown as 40 hexadecimal characters.
- Stronger than MD5, but also broken for security purposes because practical collision attacks exist.

Do not use SHA-1 for new security applications.

#### SHA-256

- Part of the SHA-2 family.
- Produces a 256-bit hash, usually shown as 64 hexadecimal characters.
- Much more secure than MD5 and SHA-1, and widely used today.

### Comparison

| Algorithm | Hash size | Hex characters | Secure today? |
| --- | --- | --- | --- |
| MD5 | 128-bit | 32 | No |
| SHA-1 | 160-bit | 40 | No |
| SHA-256 | 256-bit | 64 | Yes |

Hashing is one-way. You do not normally "decrypt" a hash. Attackers instead try to find an input that produces the same hash, often using wordlists or brute force when the original input is predictable, like a password.

### Changing a Hash Is Easy

Appending a string to the end of a file changes its hash completely. File hash before modification:

```powershell
PS C:\Users\THM\Downloads> Get-FileHash .\OpenVPN_2.5.1_I601_amd64.msi -Algorithm MD5
Algorithm Hash                             Path
_________ ____                             ____
MD5       D1A008E3A606F24590A02B853E955CF7 C:\Users\THM\Downloads\OpenVPN_2.5.1_I601_amd64.msi
```

After appending a string:

```powershell
PS C:\Users\THM\Downloads> echo "AppendTheHash" >> .\OpenVPN_2.5.1_I601_amd64.msi
PS C:\Users\THM\Downloads> Get-FileHash .\OpenVPN_2.5.1_I601_amd64.msi -Algorithm MD5
Algorithm Hash                             Path
_________ ____                             ____
MD5       9D52B46F5DE41B73418F8E0DACEC5E9F C:\Users\THM\Downloads\OpenVPN_2.5.1_I601_amd64.msi
```

This is why hash values sit at the bottom of the Pyramid of Pain. Blocking one hash causes the attacker very little pain, because a tiny change creates a new hash.

### Fast Flux

Fast Flux is a technique used by attackers and botnets to hide their C2 (Command and Control) infrastructure by constantly changing the IP addresses associated with a domain.

Normally:

```
malicious-domain.com → IP 1
```

With Fast Flux:

```
malicious-domain.com
        ↓
IP 1 → IP 2 → IP 3 → IP 4 → ...
```

## What I Did

1. Compared MD5, SHA-1 and SHA-256.
2. Changed a file hash by appending a string and re-hashing the file.
3. Checked a malicious file on VirusTotal.
4. Found the first IP address the malicious process communicated with.

## Findings

On VirusTotal, 37 security vendors and 2 sandboxes flagged the file as malicious. The popular threat label was trojan, with threat categories including trojan, downloader and dropper.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828191311.png)
*Figure: VirusTotal result. 37 security vendors flagged the file as malicious.*

The first IP address the malicious process (PID 1632) attempted to communicate with was **50.87.136.52:443**, for the domain `craftingalegacy.com`, marked suspicious. Other connections went to `g2mediainc.com`, `vipcarrental.ae` and `brinkdoepke.eu`, also marked suspicious.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828191923.png)
*Figure: Connections report. PID 1632 first connects to 50.87.136.52:443 for craftingalegacy.com.*

## What I Learned

- A hash is a fixed-size fingerprint. SHA-256 is the secure choice today.
- Changing one byte changes the whole hash, so hash blocking alone is weak.
- VirusTotal and connection reports connect a hash to vendor verdicts, domains and IPs.

## Conclusion

Hash values are useful indicators, but they are the easiest for an attacker to change. Defenders should combine hashes with higher Pyramid of Pain levels, such as domains and tools.
