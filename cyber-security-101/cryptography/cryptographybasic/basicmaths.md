# Basic Maths for Cryptography

## Overview

Two maths ideas come up again and again in cryptography: XOR and the modulo operation. This note covers both.

## Key Concepts

### XOR (Exclusive OR)

XOR compares two bits. If the bits are different, the result is 1. If the bits are the same, the result is 0.

This gives two useful results:

- `A ⊕ A = 0`
- `A ⊕ 0 = A`

XOR is commutative, which means `A ⊕ B = B ⊕ A`. It is also associative, which means `(A ⊕ B) ⊕ C = A ⊕ (B ⊕ C)`.

### XOR as Simple Encryption

XOR can be used as a basic symmetric encryption algorithm. Here, `P` is the plaintext and `K` is the secret key. The ciphertext is:

```
C = P ⊕ K
```

If we have the ciphertext `C` and the key `K`, we can recover the plaintext:

```
C ⊕ K = (P ⊕ K) ⊕ K
      = P ⊕ (K ⊕ K)
      = P ⊕ 0
      = P
```

The same key encrypts and decrypts. This is why XOR works as a simple symmetric cipher.

### Modulo Operation

The modulo operation is written as `%` or as `mod`. The expression `X % Y` gives the **remainder** when `X` is divided by `Y`.

Division can be written as:

```
a = q × n + r
```

where:

- `a` = dividend
- `n` = divisor
- `q` = quotient
- `r` = remainder (this is what `%` returns)

The remainder must always satisfy:

```
0 ≤ remainder < divisor
```

## Key Takeaways

- XOR gives 1 for different bits and 0 for the same bits.
- `A ⊕ A = 0` and `A ⊕ 0 = A`. These two facts make XOR encryption reversible with the same key.
- The modulo operation returns the remainder of a division, and the remainder is always smaller than the divisor.
