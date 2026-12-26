# Windows Authentication Hashes (NTLM)

## Objective

Crack a Windows NTLM password hash with John the Ripper.

## Tools Used

- John the Ripper (`john`) with `--format=nt`
- rockyou wordlist (`/usr/share/wordlists/rockyou.txt`)

## What I Did

### Background

NTHash is the hash format modern Windows operating system machines use to store user and service passwords. The SAM (Security Account Manager) is used to store user account information, including usernames and hashed passwords.

An NTLM hash can be acquired by dumping the SAM database. Tools such as Mimikatz can do this, or the Active Directory database file `NTDS.dit` can be used. With a hash in hand, an attacker can conduct a "pass the hash" attack instead of cracking it. But sometimes hash cracking is a viable option if there is a weak password policy.

1. In the `John-the-Ripper-The-Basics/Task05` folder, I viewed the hash file:

   ```
   cat ntlm.txt
   ```

   The hash was:

   ```
   5460C85BD858A11475115D2DD3A82333
   ```

2. I cracked it with John, using the `nt` format:

   ```
   john --format=nt --wordlist=/usr/share/wordlists/rockyou.txt ntlm.txt
   ```

   John loaded 1 password hash (NT, MD4). The password was `mushroom`.

   ![](../../assets/Pasted%20image%2020260808211935.png)

   *Figure: Viewing `ntlm.txt` and cracking it with `john --format=nt`; the password is `mushroom`.*

## Findings

- The NTLM hash `5460C85BD858A11475115D2DD3A82333` cracked to the password `mushroom`.
- John uses `--format=nt` for NTLM hashes, which are based on MD4.

## What I Learned

- Windows stores password hashes in the SAM, and domain hashes in `NTDS.dit`.
- A stolen NTLM hash can be used directly in a pass-the-hash attack, or cracked if the password is weak.
- Mimikatz is a tool used to extract these hashes.

## Conclusion

The NTLM hash cracked to `mushroom` with John and the rockyou wordlist, using `--format=nt`.
