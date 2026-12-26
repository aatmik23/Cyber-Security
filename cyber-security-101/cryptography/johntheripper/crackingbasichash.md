# Cracking Basic Hashes with John the Ripper

## Objective

Identify a series of hashes and crack them with John the Ripper using the rockyou wordlist.

## Tools Used

- John the Ripper (`john`)
- `hash-id.py` for identifying hash types
- rockyou wordlist (`/usr/share/wordlists/rockyou.txt`)
- hashes.com and [hash-identifier](https://gitlab.com/kalilinux/packages/hash-identifier/-/tree/kali/master) as other ways to find the hash algorithm

## What I Did

A useful way to think about cracking: **P = easy to solve, NP = easy to check.** Hashing a guess is easy to check, so we try many guesses.

The basic John command is:

```
john [options] [file path]
```

- `john` invokes the John the Ripper program.
- `[options]` specifies the options you want to use.
- `[file path]` is the file containing the hash you are trying to crack. If it is in the same directory, you do not need a path, just the file name.

To use a wordlist:

```
john --wordlist=[path to wordlist] [path to file]
```

- `--wordlist=` specifies wordlist mode, reading from the file you supply in the provided path.
- `[path to wordlist]` is the path to the wordlist you are using.

To tell John the hash format:

```
john --format=[format] --wordlist=[path to wordlist] [path to file]
```

- `--format=` tells John that you are giving it a hash of a specific format.
- `[format]` is the format that the hash is in.

Example usage:

```
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hash_to_crack.txt
```

To list all formats John supports, use `john --list=formats`. You can check manually or grep for your hash type, for example `john --list=formats | grep -iF "md5"`.

1. For the first hash, I ran the hash identifier in the `John-the-Ripper-The-Basics/Task04` folder:

   ```
   python3 hash-id.py
   ```

   ![](../../assets/Pasted%20image%2020260808203644.png)

   *Figure: Starting `hash-id.py` in the Task04 folder to identify the first hash.*

2. For the hash `2e728dd31fb5949bc39cac5a9f066498`, the tool listed MD5 and Domain Cached Credentials as possible hashes. Least possible hashes included RAdmin v2.x, NTLM, MD4, and MD2.

   ![](../../assets/Pasted%20image%2020260808203745.png)

   *Figure: hash-id lists MD5 as a possible hash type for `2e728dd31fb5949bc39cac5a9f066498`.*

3. I cracked it as raw MD5:

   ```
   john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hash1.txt
   ```

   John loaded 1 password hash (Raw-MD5) and cracked it. The password was `biscuit`.

   ![](../../assets/Pasted%20image%2020260808204618.png)

   *Figure: John cracks `hash1.txt` as raw MD5 and finds the password `biscuit`.*

4. I confirmed the result with the `--show` option:

   ```
   john --show --format=Raw-MD5 hash1.txt
   ```

   The output was `?:biscuit`.

   ![](../../assets/Pasted%20image%2020260808204631.png)

   *Figure: `john --show --format=Raw-MD5 hash1.txt` displays the cracked password `biscuit`.*

5. For the second hash, I ran hash-id with the hash as an argument:

   ```
   python3 hash-id.py 1A732667F3917C0F4AA98BB13011B9090C6F8065
   ```

   ![](../../assets/Pasted%20image%2020260808204731.png)

   *Figure: Running `hash-id.py` on the second hash, `1A732667F3917C0F4AA98BB13011B9090C6F8065`.*

6. The tool listed SHA-1 and MySQL5 as possible hashes.

   ![](../../assets/Pasted%20image%2020260808204742.png)

   *Figure: hash-id lists SHA-1 as a possible hash type for the second hash.*

7. I cracked it as raw SHA1. My first attempt had a typo and John reported `Error: No format matched requested name '=raw-sha1'`. The correct command was:

   ```
   john --format=raw-sha1 --wordlist=/usr/share/wordlists/rockyou.txt hash2.txt
   ```

   John loaded 1 password hash (Raw-SHA1).

   ![](../../assets/Pasted%20image%2020260808205817.png)

   *Figure: After a format typo error, John loads `hash2.txt` as Raw-SHA1 with the correct `--format=raw-sha1`.*

8. The password was `kangaroo`.

   ![](../../assets/Pasted%20image%2020260808205811.png)

   *Figure: John cracks the SHA1 hash and finds the password `kangaroo`.*

9. The third hash was:

   ```
   D7F4D3CCEE7ACD3DD7FAD3AC2BE2AAE9C44F4E9B7FB802D73136D4C53920140A
   ```

   hash-id listed SHA-256 and Haval-256 as possible hashes.

   ![](../../assets/Pasted%20image%2020260808210035.png)

   *Figure: hash-id lists SHA-256 and Haval-256 as possible types for the third hash.*

10. The fourth hash was:

    ```
    c5a60cc6bbba781c601c5402755ae1044bbf45b78d1183cbf2ca1c865b6c792cf3c6b87791344986c8a832a0f9ca8d0b4afd3d9421a149d57075e1b4e93f90bf
    ```

    hash-id listed SHA-512 and Whirlpool as possible hashes, with SHA-512(HMAC) and Whirlpool(HMAC) as least possible. SHA-512 did not work for this hash, so it is Whirlpool.

    ![](../../assets/Pasted%20image%2020260808210343.png)

    *Figure: hash-id lists SHA-512 and Whirlpool as possible types for the fourth hash, `c5a60cc6bbba781c601c...`.*

## Findings

| Hash | Identified as | Password |
| --- | --- | --- |
| `2e728dd31fb5949bc39cac5a9f066498` | MD5 (`raw-md5`) | `biscuit` |
| `1A732667F3917C0F4AA98BB13011B9090C6F8065` | SHA-1 (`raw-sha1`) | `kangaroo` |
| `D7F4D3CCEE7ACD3DD7FAD3AC2BE2AAE9C44F4E9B7FB802D73136D4C53920140A` | SHA-256 or Haval-256 | Not shown in the screenshots |
| `c5a60cc6bbba781c601c5402755ae1044bbf45b78d1183cbf2ca1c865b6c792cf3c6b87791344986c8a832a0f9ca8d0b4afd3d9421a149d57075e1b4e93f90bf` | Whirlpool (SHA-512 did not work) | Not shown in the screenshots |

## What I Learned

- Identify the hash type first, then pass the matching `--format` to John.
- A small typo in the format name stops John with an error. The format name must match exactly.
- `john --list=formats` shows every format John supports, and grep can filter the list.
- `john --show` displays already-cracked passwords.
- When two algorithms are possible, such as SHA-512 and Whirlpool, trying one and failing tells you to try the other.

## Conclusion

The MD5 hash cracked to `biscuit` and the SHA1 hash cracked to `kangaroo`, both with the rockyou wordlist. The longer hashes were identified as SHA-256/Haval-256 and Whirlpool.
