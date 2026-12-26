# Dark Matter Room: Breaking Weak RSA

## Objective

Decrypt the files in the room by recovering the RSA private key. The public key uses a small modulus `n`, so `n` can be factored to get the private key.

## Tools Used

- Linux terminal on the TryHackMe machine
- A factoring calculator (the "Factor" action in the screenshot)
- An RSA calculator for the totient and the private exponent `d`

## What I Did

1. I moved to the `/tmp/` directory and listed the files.

   ```
   cd /tmp/
   ls
   ```

   The listing showed `encrypted_aes_key.bin` and `public_key.txt`, along with other system files.

   ![](../assets/Pasted%20image%2020260815122958.png)

   *Figure: Listing `/tmp/` shows `encrypted_aes_key.bin` and `public_key.txt`.*

2. I read the public key file.

   ```
   cat public_key.txt
   ```

   It contained:

   ```
   n=340282366920938460843936948965011886881
   e=65537
   ```

   ![](../assets/Pasted%20image%2020260815122948.png)

   *Figure: `cat public_key.txt` shows the RSA modulus `n` and exponent `e=65537`.*

3. I factored `n`. The calculator showed that the 39-digit number splits into two primes:

   ```
   340282366920938460843936948965011886881
     = 18446744073709551533 × 18446744073709551557
   ```

   ![](../assets/Pasted%20image%2020260815122934.png)

   *Figure: Factoring `n` gives the two prime factors 18446744073709551533 and 18446744073709551557.*

4. With the two primes known, I used an RSA calculator. It computed the totient `tot(n)` and confirmed that `e=65537` is coprime to `tot(n)`. It then computed `d`, the modular multiplicative inverse of `e` modulo `tot(n)`:

   ```
   d = 196442361873243903843228745541797845217
   ```

   ![](../assets/Pasted%20image%2020260815135517.png)

   *Figure: The RSA calculator shows `n`, `tot(n)`, `e=65537` coprime to `tot(n)`, and the calculated private exponent `d`.*

5. With the private key recovered, I decrypted the files. The tool showed a success message.

   ![](../assets/Pasted%20image%2020260815135021.png)

   *Figure: A "Success" dialog says "Files decrypted successfully!"*

## Findings

- The RSA modulus was only 39 digits, so it could be factored into its two primes: `18446744073709551533 × 18446744073709551557`.
- From the primes, the private exponent `d = 196442361873243903843228745541797845217` was calculated.
- The files were decrypted successfully with the recovered key.

## What I Learned

- RSA security depends on `n` being too large to factor. A small `n` can be factored, and then the private key can be rebuilt.
- The steps are: factor `n` into `p` and `q`, compute the totient, then compute `d` as the inverse of `e`.

## Conclusion

The room's RSA key was weak because the modulus was small. Factoring `n` gave the primes, the primes gave `d`, and the files decrypted successfully.
