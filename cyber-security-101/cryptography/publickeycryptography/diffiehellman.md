# Diffie-Hellman Key Exchange

## Overview

Diffie-Hellman lets two people agree on a shared secret key over an insecure channel. Each person keeps a private number secret, exchanges a public value, and both arrive at the same key.

## Key Concepts

The diagram uses Alice and Bob with small example numbers:

1. Alice and Bob agree on `p` and `g`, for example 29 and 3.
2. Alice privately chooses `a`, for example 13. Bob privately chooses `b`, for example 15.
3. Alice calculates `A = g^a mod p = 3^13 mod 29 = 19` and sends `A` to Bob.
4. Bob calculates `B = g^b mod p = 3^15 mod 29 = 26` and sends `B` to Alice.
5. Alice calculates `key = B^a mod p = 26^13 mod 29 = 10`. Bob calculates `key = A^b mod p = 19^15 mod 29 = 10`. Both get the same key: **10**.

![](../../assets/Pasted%20image%2020260807005538.png)

*Figure: Diffie-Hellman example — Alice and Bob agree on `p=29` and `g=3`, exchange `A=19` and `B=26`, and both derive the shared key 10.*

## Key Takeaways

- `p` and `g` are agreed in public. The private values `a` and `b` are never sent.
- Each side sends a public value: `A = g^a mod p` and `B = g^b mod p`.
- Both sides compute the same shared key: `B^a mod p = A^b mod p`.
