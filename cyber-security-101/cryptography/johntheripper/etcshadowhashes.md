# Cracking `/etc/shadow` Hashes

## Objective

Combine copies of `/etc/passwd` and `/etc/shadow` into one file that John the Ripper can read, then crack the root password hash.

## Tools Used

- `unshadow` (part of the John the Ripper suite)
- John the Ripper (`john`)
- rockyou wordlist (`/usr/share/wordlists/rockyou.txt`)

## What I Did

The `/etc/shadow` file is where password hashes are stored on Linux machines. It also holds the date of the last password change and password expiration information. You must have sufficient privileges to access the hashes.

To crack `/etc/shadow` passwords, you must combine it with the `/etc/passwd` file so John can understand the data it is being given. This is called unshadowing, and the John suite has a built-in tool for it called `unshadow`:

```
unshadow [path to passwd] [path to shadow]
```

- `unshadow` invokes the unshadow tool.
- `[path to passwd]` is the file containing the copy of `/etc/passwd` taken from the lab machine.
- `[path to shadow]` is the file containing the copy of `/etc/shadow` taken from the lab machine.

Example:

```
unshadow local_passwd local_shadow > unshadowed.txt
```

In this example, `local_passwd` contains the `/etc/passwd` line for the root user:

```
root:x:0:0::/root:/bin/bash
```

And `local_shadow` contains the `/etc/shadow` line for the root user:

```
root:$6$2nwjN454g.dv4HN/$m9Z/r2xVfweYVkrr.v5Ft8Ws3/YYksfNwq96UL1FX0OJjY1L6l.DS3KEVsZ9rOVLB/ldTeEL/OIhJZ4GMFMGA0:18576::::::
```

The `$6$` prefix shows this is a sha512crypt hash, so the John format is `--format=sha512crypt`:

```
john --wordlist=/usr/share/wordlists/rockyou.txt --format=sha512crypt unshadowed.txt
```

The flow is:

```
local_passwd  ─┐
               ├──→ unshadow → unshadowed.txt
local_shadow  ─┘
```

A simple example of unshadowing: before, `/etc/passwd` has `alice:x:1000:1000:Alice:/home/alice:/bin/bash` and `/etc/shadow` has `alice:$6$abc123$HASHHERE:...`. After `unshadow`, they merge into one line: `alice:$6$abc123$HASHHERE:1000:1000:Alice:/home/alice:/bin/bash`.

![](../../assets/Pasted%20image%2020260814204356.png)

*Figure: Simple example of unshadowing — the passwd and shadow lines for alice merge into one line with the hash in place of `x`.*

1. In the lab, I ran John on the combined file `etc_hashes.txt` with the rockyou wordlist. John recognised the hash by itself and loaded 1 password hash (sha512crypt, crypt(3) `$6$`), with an iteration count of 5000:

   ```
   john --wordlist=/usr/share/wordlists/rockyou.txt etc_hashes.txt
   ```

   ![](../../assets/Pasted%20image%2020260808213330.png)

   *Figure: John loads the sha512crypt hash from `etc_hashes.txt` and starts cracking with the rockyou wordlist.*

2. I displayed the cracked result. A first attempt with a misspelled option (`--fomat=sha512crypt`) gave an "Unknown option" error. The correct command was:

   ```
   john --show --format=sha512crypt etc_hashes.txt
   ```

   The output was `root:1234:18576::::::`, followed by "1 password hash cracked, 0 left". So the root password was `1234`.

   ![](../../assets/Pasted%20image%2020260808213312.png)

   *Figure: `john --show --format=sha512crypt etc_hashes.txt` shows the cracked root password, `1234`.*

## Findings

- The root hash used sha512crypt (`$6$` prefix).
- The root password was `1234`, cracked with the rockyou wordlist.

## What I Learned

- `/etc/shadow` holds the hashes, but John needs the passwd and shadow files combined. `unshadow` does this merge.
- The `$6$` prefix identifies sha512crypt, and John can often detect the format on its own.
- A misspelled flag, such as `--fomat`, makes John stop with an "Unknown option" error.

## Conclusion

After unshadowing the passwd and shadow files, John cracked the root sha512crypt hash. The password was `1234`.
