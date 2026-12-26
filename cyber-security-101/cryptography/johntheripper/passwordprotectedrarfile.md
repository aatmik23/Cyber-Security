# Cracking a Password-Protected RAR File

## Objective

Extract the password hash from a protected RAR archive and crack it with John the Ripper.

## Tools Used

- `rar2john`
- John the Ripper (`john`)
- rockyou wordlist (`/usr/share/wordlists/rockyou.txt`)
- `unrar`

## What I Did

RAR archives are compressed files created by the WinRAR archive manager. Like Zip files, they compress folders and files.

John cannot read a RAR file directly. The `rar2john` tool converts the RAR file into a hash format that John can understand:

```
rar2john [rar file] > [output file]
```

For example:

```
/opt/john/rar2john rarfile.rar > rar_hash.txt
```

1. In the `John-the-Ripper-The-Basics/Task10` folder, I converted `secure.rar` into a hash file and checked the result:

   ```
   rar2john secure.rar > hash.txt
   ls
   cat hash.txt
   ```

   The hash line started with `secure.rar:$rar5$16$b7b0ffc959b2bc55ffb712fc0293159b$15$...`. The `$rar5$` part shows it is a RAR5 hash. I also checked John's supported formats:

   ```
   john --list=formats | grep -iF "rar"
   ```

   The list included `rar` and `RAR5`.

   ![](../../assets/Pasted%20image%2020260814213443.png)

   *Figure: Running `rar2john secure.rar > hash.txt`, viewing the `$rar5$` hash, and grepping John's format list for "rar".*

2. I cracked the hash with the rockyou wordlist:

   ```
   john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
   ```

   John loaded 1 password hash (RAR5, PBKDF2-SHA256) with an iteration count of 32768. The password was `password`.

   ![](../../assets/Pasted%20image%2020260814213414.png)

   *Figure: John cracks the RAR5 hash and finds the password `password` for `secure.rar`.*

3. With the password known, I started extracting the archive:

   ```
   ls
   unrar x secure.rar
   ```

   UNRAR 7.00 started and asked for the password for `secure.rar`.

   ![](../../assets/Pasted%20image%2020260814213615.png)

   *Figure: Running `unrar x secure.rar` starts UNRAR, which prompts for the archive password.*

## Findings

- The archive `secure.rar` used RAR5 protection.
- The password was `password`, cracked with the rockyou wordlist.

## What I Learned

- `rar2john` converts a RAR archive into a hash John can crack.
- The `$rar5$` marker in the hash identifies the RAR5 format.
- `john --list=formats | grep -iF "rar"` confirms which RAR formats John supports.

## Conclusion

Converting `secure.rar` with `rar2john` and cracking the hash with John gave the password `password`, ready to use with `unrar x secure.rar`.
