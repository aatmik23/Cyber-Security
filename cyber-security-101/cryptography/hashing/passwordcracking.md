# Password Cracking with Hashcat

## Objective

Crack three password hashes from the Hashing Basics lab using hashcat and the rockyou wordlist. Each hash uses a different algorithm, so each needs a different hashcat mode.

## Tools Used

- hashcat (v6.2.6)
- rockyou wordlist (`~/rockyou.txt`)
- The hashcat example hashes page: https://hashcat.net/wiki/doku.php?id=example_hashes

## What I Did

Hash cracking works by hashing many different inputs and comparing the results with the target hash. Tools for this include hashcat and John the Ripper. A salt does not stop this; the guesses are hashed with the salt and compared.

The basic hashcat command is:

```
hashcat -m <hash_type> -a <attack_mode> hashfile wordlist
```

- `-m <hash_type>` specifies the hash type in numeric format. For example, `-m 1000` is for NTLM. Check the official documentation (`man hashcat`) and the [example hashes page](https://hashcat.net/wiki/doku.php?id=example_hashes) to find the hash type code to use.
- `-a <attack_mode>` specifies the attack mode. For example, `-a 0` is straight mode, which tries one password from the wordlist after the other.
- `hashfile` is the file containing the hash you want to crack.
- `wordlist` is the wordlist you want to use in your attack.

1. In the `Hashing-Basics/Task-6` folder, I listed the files (`hash1.txt` to `hash4.txt`) and started on the first hash. It was a bcrypt hash, which is hashcat mode 3200:

   ```
   hashcat -m 3200 -a 0 hash1.txt ~/rockyou.txt
   ```

   ![](../../assets/Pasted%20image%2020260808123849.png)

   *Figure: Listing the hash files and starting hashcat in mode 3200 (bcrypt) on `hash1.txt`.*

2. Hashcat cracked the bcrypt hash. The status was "Cracked", the hash mode was `3200 (bcrypt $2*$, Blowfish (Unix))`, and the password was `85208520`. It took 32 seconds at 455 H/s. Bcrypt is slow by design, which is why the speed is low.

   ![](../../assets/Pasted%20image%2020260808123915.png)

   *Figure: Hashcat reports "Status: Cracked" for the bcrypt hash, with the password `85208520`.*

3. For the second hash, I checked the hashcat example hashes page. SHA2-256 is mode **1400**.

   ![](../../assets/Pasted%20image%2020260808123933.png)

   *Figure: The hashcat example hashes table shows mode 1400 for SHA2-256.*

4. I ran hashcat on the second hash:

   ```
   hashcat -m 1400 -a 0 hash2.txt ~/rockyou.txt
   ```

   ![](../../assets/Pasted%20image%2020260808124018.png)

   *Figure: Starting hashcat in mode 1400 (SHA2-256) on `hash2.txt`.*

5. The SHA-256 hash cracked almost instantly. The password was `halloween`, found at 53849 H/s. This is much faster than bcrypt.

   ![](../../assets/Pasted%20image%2020260808123952.png)

   *Figure: Hashcat reports "Status: Cracked" for the SHA2-256 hash, with the password `halloween`.*

6. The third hash was saved in `~/Hashing-Basics/Task-6/hash3.txt`. It started with `$6$`, which means sha512crypt.

   ![](../../assets/Pasted%20image%2020260808124549.png)

   *Figure: The third hash starts with `$6$`, showing it is a sha512crypt hash saved in `hash3.txt`.*

7. On the example hashes page, sha512crypt (`$6$`, SHA512 Unix) is mode **1800**.

   ![](../../assets/Pasted%20image%2020260808124602.png)

   *Figure: The hashcat example hashes table shows mode 1800 for sha512crypt `$6$`.*

8. I ran hashcat on the third hash:

   ```
   hashcat -m 1800 -a 0 hash3.txt ~/rockyou.txt
   ```

   ![](../../assets/Pasted%20image%2020260808124906.png)

   *Figure: Starting hashcat in mode 1800 (sha512crypt) on `hash3.txt`.*

9. The sha512crypt hash cracked. The password was `spaceman`. It took 46 seconds.

   ![](../../assets/Pasted%20image%2020260808124925.png)

   *Figure: Hashcat reports "Status: Cracked" for the sha512crypt hash, with the password `spaceman`.*

## Findings

| Hash file | Algorithm | Hashcat mode | Password | Time |
| --- | --- | --- | --- | --- |
| `hash1.txt` | bcrypt | 3200 | `85208520` | 32 seconds |
| `hash2.txt` | SHA2-256 | 1400 | `halloween` | Under 1 second |
| `hash3.txt` | sha512crypt (`$6$`) | 1800 | `spaceman` | 46 seconds |

## What I Learned

- The `-m` mode must match the hash type. The example hashes page gives the right mode number for each algorithm.
- Bcrypt is designed so that hashing on a GPU does not provide any speed improvement over using a CPU. This helps it resist cracking, which is why it ran at only 455 H/s.
- A fast hash like SHA-256 cracks very quickly with a wordlist, even though the password was a normal word.

## Conclusion

All three hashes were cracked with hashcat and the rockyou wordlist. The main work was identifying each hash type and choosing the correct mode: 3200 for bcrypt, 1400 for SHA2-256, and 1800 for sha512crypt.
