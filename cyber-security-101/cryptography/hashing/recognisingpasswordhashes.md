# Recognising Password Hashes

## Overview

Before cracking a hash, you need to know what type it is. This note covers hash recognition tools, Linux password hashes in `/etc/shadow`, and Windows password hashes.

## Key Concepts

### Hash Recognition Tools

Automated hash recognition tools such as [hashID](https://pypi.org/project/hashID/) exist, but they are unreliable for many formats. Context helps: a hash from a web application database is more likely to be MD5 than NTLM (NT LAN Manager).

### Linux Password Hashes

On Linux, password hashes are stored in `/etc/shadow`, which is normally only readable by root. They used to be stored in `/etc/passwd`, which was readable by everyone.

The `shadow` file contains the password information. Each line contains nine fields, separated by colons (`:`). The first two fields are the login name and the encrypted password. See `man 5 shadow` for details.

The password field contains the hashed passphrase with four components: prefix (algorithm ID), options (parameters), salt, and hash. It is saved in the format:

```
$prefix$options$salt$hash
```

See `man 5 crypt` for details.

| Prefix | Algorithm |
| --- | --- |
| `$y$` | yescrypt — a scalable hashing scheme, the default and recommended choice in new systems |
| `$gy$` | gost-yescrypt — uses the GOST R 34.11-2012 hash function and the yescrypt hashing method |
| `$7$` | scrypt — a password-based key derivation function |
| `$2b$`, `$2y$`, `$2a$`, `$2x$` | bcrypt — a hash based on the Blowfish block cipher, originally developed for OpenBSD but supported on recent FreeBSD, NetBSD, Solaris 10 and newer, and several Linux distributions |
| `$6$` | sha512crypt — a hash based on SHA-2 with 512-bit output, originally developed for GNU libc and commonly used on older systems |
| `$md5` | SunMD5 — a hash based on the algorithm originally developed for Solaris |
| `$1$` | md5crypt — a hash based on the MD5 algorithm, originally developed for FreeBSD |

### Example `/etc/shadow` Line

```
root@TryHackMe# sudo cat /etc/shadow | grep strategos
strategos:$y$j9T$76UzfgEM5PnymhQ7TlJey1$/OOSg64dhfF.TigVPdzqiFang6uZA4QA1pzzegKdVm4:19965:0:99999:7:::
```

The fields are separated by colons. The important ones are the username and the hash algorithm, salt, and hash value. The second field has the format `$prefix$options$salt$hash`.

In this example, there are four parts separated by `$`:

- `y` indicates the hash algorithm used, **yescrypt**
- `j9T` is a parameter passed to the algorithm
- `76UzfgEM5PnymhQ7TlJey1` is the salt used
- `/OOSg64dhfF.TigVPdzqiFang6uZA4QA1pzzegKdVm4` is the hash value

### MS Windows Passwords

An NTLM hash and an MD5 hash can look identical. NTLM is based on MD4. On Windows, password hashes are stored in the SAM (Security Accounts Manager). Tools like mimikatz exist to circumvent MS Windows security. The hashes found there are split into NT hashes and LM hashes.

## Key Takeaways

- Tools like hashID can guess a hash type, but they are unreliable. Use context as well.
- Linux hashes live in `/etc/shadow`, readable only by root. The format is `$prefix$options$salt$hash`.
- The prefix tells you the algorithm: `$y$` is yescrypt, `$6$` is sha512crypt, `$1$` is md5crypt.
- Windows hashes are stored in the SAM and split into NT and LM hashes.
