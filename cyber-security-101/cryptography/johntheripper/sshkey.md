# Cracking an SSH Private Key Passphrase

## Objective

Convert a passphrase-protected SSH private key into a hash and crack the passphrase with John the Ripper.

## Tools Used

- `ssh2john` (`/opt/john/ssh2john.py`)
- John the Ripper (`john`)
- rockyou wordlist (`/usr/share/wordlists/rockyou.txt`)

## What I Did

`id_rsa` is a **private SSH key file**. If it is protected with a passphrase, that passphrase can be attacked like a password:

```
id_rsa
  ↓
ssh2john
  ↓
SSH hash representation
  ↓
John tries password guesses
  ↓
correct passphrase
  ↓
unlock/use id_rsa
  ↓
SSH authentication
```

The `ssh2john` tool converts the `id_rsa` private key, which is used to log in to the SSH session, into a hash format John can crack. It is run with Python:

```
python3 /opt/john/ssh2john.py
ssh2john [id_rsa private key file] > [output file]
```

1. In the `John-the-Ripper-The-Basics/Task11` folder, I converted the key and checked the output:

   ```
   python3 /opt/john/ssh2john.py id_rsa > id_rsa_hash.txt
   ls
   cat id_rsa_hash.txt
   ```

   The hash line started with `id_rsa:$sshng$1$16$3A98F468854BB3836BF689310D864CE9$1200$...`.

   ![](../../assets/Pasted%20image%2020260814214623.png)

   *Figure: Running `ssh2john.py` on `id_rsa` creates `id_rsa_hash.txt` containing the `$sshng$` hash.*

2. I cracked the hash with the rockyou wordlist:

   ```
   john --wordlist=/usr/share/wordlists/rockyou.txt id_rsa_hash.txt
   ```

   John loaded 1 password hash (SSH, SSH private key). The passphrase was `mango`.

   ![](../../assets/Pasted%20image%2020260814214712.png)

   *Figure: John cracks the SSH key hash and finds the passphrase `mango` for `id_rsa`.*

## Findings

- The `id_rsa` private key was protected with the passphrase `mango`.
- The passphrase was in the rockyou wordlist, so it cracked quickly.

## What I Learned

- A private key file alone is not the end of the attack. Its passphrase can be cracked offline.
- `ssh2john` turns the key into a hash, and John attacks it like any other password hash.
- A weak passphrase, such as a single dictionary word, gives little protection.

## Conclusion

Converting `id_rsa` with `ssh2john` and cracking the hash with John recovered the passphrase `mango`, which unlocks the private key.
