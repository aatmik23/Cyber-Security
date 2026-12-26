# RSA

## Overview

RSA is a public-key encryption algorithm that enables secure data transmission over insecure channels.

## Key Concepts

### The Maths That Makes It Secure

RSA security rests on the mathematically difficult problem of factoring a large number. Multiplying two large prime numbers is a straightforward operation, but reversing it is hard.

For example:

- Prime number 1: `982451653031`
- Prime number 2: `169743212279`
- Their product: `982451653031 × 169743212279 = 166764499494295486767649`

In real use, the numbers are far larger, around 600 digits.

### Worked Example

- Bob chooses two prime numbers: `p = 157` and `q = 199`. He calculates `n = p × q = 31243`.
- With `φ(n) = n − p − q + 1 = 31243 − 157 − 199 + 1 = 30888`, Bob selects `e = 163` such that `e` is relatively prime to `φ(n)`. He also selects `d = 379`, where `e × d = 1 mod φ(n)`. That is, `e × d = 163 × 379 = 61777`, and `61777 mod 30888 = 1`. The public key is `(n, e)`, that is `(31243, 163)`, and the private key is `(n, d)`, that is `(31243, 379)`.
- Say the value they want to encrypt is `x = 13`. Alice calculates and sends `y = x^e mod n = 13^163 mod 31243 = 16341`.
- Bob decrypts the received value by calculating `x = y^d mod n = 16341^379 mod 31243 = 13`. This way, Bob recovers the value that Alice sent.

### Symbols Used

- `p` and `q` are large prime numbers.
- `n` is the product of `p` and `q`.
- The public key is `n` and `e`.
- The private key is `n` and `d`.
- `m` represents the original message, that is, the plaintext.
- `c` represents the encrypted text, that is, the ciphertext.

## Key Takeaways

- RSA is secure because factoring a large number back into its primes is mathematically difficult.
- The public key is `(n, e)` and the private key is `(n, d)`, where `n = p × q`.
- Encryption raises the message to the power `e` modulo `n`. Decryption raises the ciphertext to the power `d` modulo `n`.
