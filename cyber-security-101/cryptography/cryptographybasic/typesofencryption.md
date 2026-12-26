# Types of Encryption

## Overview

The two main categories of encryption are **symmetric** and **asymmetric** encryption.

## Key Concepts

### Symmetric Encryption

Symmetric encryption uses the **same key** to encrypt and decrypt. Alice encrypts with the shared secret key, and Bob decrypts with the same shared secret key.

![](../../assets/Pasted%20image%2020260806211118.png)

*Figure: Symmetric encryption — Alice and Bob both use the same shared secret key.*

Examples of symmetric algorithms:

| Algorithm | Full name | Key size |
| --- | --- | --- |
| DES | Data Encryption Standard | 56-bit key |
| 3DES | Triple DES | 168 bits |
| AES | Advanced Encryption Standard | 128, 192, or 256 bits |

DES uses only a 56-bit key, so it can be broken quickly. AES is the modern choice from this list, with key sizes of 128, 192, or 256 bits.

The shared key must be sent through an already secure channel, such as:

- A trusted courier
- An encrypted USB drive
- A secure VPN
- A protected internal network

Sharing the key safely is the main problem with symmetric encryption.

### Asymmetric Encryption

**Asymmetric cryptography** encrypts data using a public key, so it is also called **public key cryptography**. Each person has a public key and a private key. Data encrypted with the public key can be decrypted with the private key.

![](../../assets/Pasted%20image%2020260806212915.png)

*Figure: Asymmetric encryption — Alice encrypts with Bob's public key, and Bob decrypts with his private key.*

Examples of asymmetric algorithms:

- RSA
- Diffie-Hellman
- ECC (Elliptic Curve Cryptography)

Asymmetric encryption is slow compared to symmetric encryption. A 2048-bit key is the recommended minimum key size.

How Alice and Bob exchange messages:

```
Alice                          Bob
------                         ------
Public Key  ---------------->  Public Key
Private Key                    Private Key

Alice → Bob:
Encrypt with Bob's Public Key
Bob decrypts with Bob's Private Key

Bob → Alice:
Encrypt with Alice's Public Key
Alice decrypts with Alice's Private Key
```

## Key Takeaways

- Symmetric encryption uses one shared secret key for both encryption and decryption. Examples are DES, 3DES, and AES.
- The shared key must be exchanged over a secure channel.
- Asymmetric encryption uses a public key to encrypt and a private key to decrypt. Examples are RSA, Diffie-Hellman, and ECC.
- Asymmetric encryption is slow, and 2048 bits is the recommended minimum key size.
