# Cracking a Password-Protected Zip File

## Objective

Extract the password hash from a protected Zip archive and crack it with John the Ripper.

## Tools Used

- `zip2john`
- John the Ripper (`john`)
- rockyou wordlist (`/usr/share/wordlists/rockyou.txt`)
- hashes.com for hash identification

## What I Did

John cannot read a Zip file directly. The `zip2john` tool converts the Zip file into a hash format that John can understand and hopefully crack:

```
zip2john [options] [zip file] > [output file]
```

For example:

```
zip2john zipfile.zip > zip_hash.txt
```

1. In the `John-the-Ripper-The-Basics/Task09` folder, I converted the archive:

   ```
   zip2john secure.zip > hash.txt
   ```

   The output mentioned `secure.zip/zippy/flag.txt` with PKZIP encryption, so the archive contains a `flag.txt` file inside a `zippy` folder.

   ![](../../assets/Pasted%20image%2020260814212328.png)

   *Figure: Running `zip2john secure.zip > hash.txt` shows the archive contains `zippy/flag.txt` with PKZIP encryption.*

2. I checked the hash on hashes.com. It identified the possible algorithm as PKZIP (Compressed).

   ![](../../assets/Pasted%20image%2020260814212338.png)

   *Figure: hashes.com identifies the extracted hash as PKZIP.*

3. I cracked the hash with John, using the `pkzip` format:

   ```
   john --format=pkzip --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
   ```

   John loaded 1 password hash (PKZIP). The password was `pass123`.

   ![](../../assets/Pasted%20image%2020260814212409.png)

   *Figure: John cracks the PKZIP hash and finds the password `pass123` for `secure.zip/zippy/flag.txt`.*

## Findings

- The archive `secure.zip` used PKZIP encryption and contains `zippy/flag.txt`.
- The password was `pass123`, cracked with the rockyou wordlist.

## What I Learned

- `zip2john` converts a Zip archive into a hash John can crack.
- The hash can be identified as PKZIP, and John needs `--format=pkzip` for it.

## Conclusion

Converting `secure.zip` with `zip2john` and cracking the PKZIP hash with John gave the password `pass123`.
