# Dark Matter Room — RSA Decryption Practical

**Author:** Aatmik Mishra, B.Tech CSE student
**Platform:** TryHackMe

| Item | Detail |
|---|---|
| Lab | TryHackMe — Dark Matter (RSA decryption) |
| Tools | Linux terminal, online integer factor calculator, online RSA calculator |
| Skills demonstrated | RSA key analysis, integer factorisation, totient and modular inverse calculation, private key recovery |
| Result | Private exponent `d` recovered. Files decrypted successfully. |

## Objective

To recover an RSA private key from a weak public key and use it to decrypt the protected files in the lab. The public key modulus `n` was small enough to factor, so the private exponent `d` could be calculated from the public values.

## Tools Used

- Linux terminal on the TryHackMe machine (`cd`, `ls`, `cat`)
- Online integer factor calculator (Factor operation)
- Online RSA calculator (totient, coprime check, and modular inverse)

## What I Did

1. **Checked the lab files.** I moved to the `/tmp` directory and listed its contents. It contained `dock-replace.log`, `encrypted_aes_key.bin`, `public_key.txt`, and `snap-private-tmp`.

   ![](../cyber-security-101/assets/Pasted%20image%2020260815122958.png)
   *Figure: Listing the files in `/tmp`, including `encrypted_aes_key.bin` and `public_key.txt`.*

2. **Read the RSA public key.** I opened `public_key.txt` with `cat`. It gave the modulus `n = 340282366920938460843936948965011886881` and the public exponent `e = 65537`.

   ![](../cyber-security-101/assets/Pasted%20image%2020260815122948.png)
   *Figure: Contents of `public_key.txt`: the values of `n` and `e`.*

3. **Factored the modulus.** RSA security depends on `n` being too large to factor. This `n` has only 39 digits, so I entered it into a factor calculator. It split into two primes:
   - `p = 18446744073709551533`
   - `q = 18446744073709551557`

   Multiplying them back, `18446744073709551533 × 18446744073709551557 = 340282366920938460843936948965011886881`, which matches `n`.

   ![](../cyber-security-101/assets/Pasted%20image%2020260815122934.png)
   *Figure: Factoring `n` (39 digits) into its two prime factors, `p` and `q`.*

4. **Calculated the private exponent.** In an RSA calculator, I computed the totient `tot(n) = φ(n) = (p - 1) × (q - 1) = 340282366920938460807043460817592783792`. I confirmed that `e = 65537` and `tot(n)` are coprime. I then calculated `d`, the modular multiplicative inverse of `e` modulo `tot(n)`:
   - `d = 196442361873243903843228745541797845217`

   ![](../cyber-security-101/assets/Pasted%20image%2020260815135517.png)
   *Figure: RSA calculator showing `tot(n)`, the coprime check for `e`, and the calculated private exponent `d`.*

5. **Decrypted the files.** With the private key recovered, I ran the decryption. The lab showed a success message: "Files decrypted successfully!"

   ![](../cyber-security-101/assets/Pasted%20image%2020260815135021.png)
   *Figure: Success dialog confirming the files were decrypted.*

## Findings

| Value | Result |
| --- | --- |
| Modulus `n` | `340282366920938460843936948965011886881` (39 digits) |
| Public exponent `e` | `65537` |
| Prime factor `p` | `18446744073709551533` |
| Prime factor `q` | `18446744073709551557` |
| Totient `tot(n) = (p - 1)(q - 1)` | `340282366920938460807043460817592783792` |
| Private exponent `d` | `196442361873243903843228745541797845217` |
| Decryption result | "Files decrypted successfully!" |

The weakness was the size of the key. A 39-digit modulus can be factored with a simple online calculator, and once `p` and `q` are known, the private exponent `d` follows directly from the public exponent `e`.

**Verdict:** Key broken with public information only. I used only `public_key.txt` (`n` and `e = 65537`), a factor calculator, and an RSA calculator. No password, exploit, or access to the private key was needed. The factors check out: `p × q = n` exactly. The lab confirmed the result with "Files decrypted successfully!"

## Skills Demonstrated

- **RSA fundamentals:** Worked with the public key pair (`n`, `e`), prime factors `p` and `q`, totient `φ(n) = (p - 1)(q - 1)`, and private exponent `d`.
- **Weak key identification:** Recognised that a 39-digit modulus is far too small and can be factored directly.
- **Private key recovery:** Calculated `d` as the modular inverse of `e` modulo `φ(n)`, after checking `e` and `φ(n)` are coprime.
- **Verification:** Multiplied `p × q` back to confirm it equals `n` before using the recovered key.

## What I Learned

- An RSA public key is only the pair (`n`, `e`). The private key stays safe only because factoring a large `n` back into `p` and `q` is meant to be impractical.
- If `n` is small, factoring it breaks the key completely. From `p` and `q` I could compute `tot(n)` and then `d`, the private exponent.
- The public exponent `e = 65537` is a common choice. It was not the problem here; the small modulus was.
- Real systems must use large RSA keys. A short key gives a false sense of security, because the encryption can be reversed by anyone with the public key.

## Conclusion

I recovered the RSA private key in this TryHackMe room by factoring the small 39-digit modulus `n` into its primes `p` and `q`, calculating `tot(n)`, and deriving the private exponent `d` from `e = 65537`. With the private key recovered, the protected files decrypted successfully. This shows why RSA keys must be large enough that factoring `n` is not feasible.
