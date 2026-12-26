# Introduction to Gobuster

## Overview

Gobuster is an enumeration tool. It brute-forces web directories and files, DNS subdomains, Google Cloud Storage buckets, and Amazon S3 buckets.

## Key Concepts

- **Enumeration** is the act of listing all the available resources, whether they are accessible or not. For example, Gobuster enumerates web directories.
- **Brute force** is the act of trying every possibility until a match is found.

## Practical Steps / Commands

Enumerate directories on a website:

```bash
gobuster dir -u "http://www.example.thm/" -w /usr/share/wordlists/dirb/small.txt -t 64
```

## Key Takeaways

- Enumeration lists resources. Brute force tries possibilities until one matches.
- Gobuster combines both ideas using a wordlist.
