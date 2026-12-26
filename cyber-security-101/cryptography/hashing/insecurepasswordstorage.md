# Insecure Password Storage

## Overview

How passwords are stored decides how much damage a database leak causes. This note covers three insecure storage practices, rainbow tables, and salts.

## Key Concepts

### Three Insecure Practices

There are **three insecure practices** when it comes to storing passwords:

- Storing passwords in plaintext
- Storing passwords using a deprecated encryption
- Storing passwords using an insecure hashing algorithm

### Rainbow Tables

A **rainbow table** is a lookup table of hashes to plaintexts. With one, you can quickly find out what password a user had, just from the hash.

| Hash | Password |
| --- | --- |
| `02c75fb22c75b23dc963c7eb91a062cc` | `zxcvbnm` |
| `b0baee9d279d34fa1dfd71aadb908c3f` | `11111` |
| `c44a471bd78cc6c2fea32b9fe028d30a` | `asdfghjkl` |

Online lookup sites such as CrackStation and hashes.com work in a similar way. In the screenshot, one hash was checked and found: `5b31f93c09ad1d065c0491b764d04933` matched the password `tryhackme`.

![](../../assets/Pasted%20image%2020260808115859.png)

*Figure: A hash lookup site reports "1 hashes were checked: 1 found 0 not found" and shows the hash matched the password `tryhackme`.*

### Salts

A salt is a randomly generated value stored in the database. It should be unique to each user. Hash functions like bcrypt and scrypt handle salting automatically. Salts do not need to be kept private.

## Key Takeaways

- Never store passwords in plaintext, with deprecated encryption, or with an insecure hashing algorithm.
- Rainbow tables and lookup sites can turn a known hash back into its password.
- A unique salt per user defends against these lookups, and bcrypt and scrypt handle salts automatically.
