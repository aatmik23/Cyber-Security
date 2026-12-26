# Common Uses of Public Key Cryptography

## Overview

Public key cryptography is used in two main ways: sharing keys for fast symmetric encryption, and verifying identity.

## Key Concepts

### Sharing a Symmetric Key

Asymmetric encryption is slow, and symmetric encryption is fast. So in practice, RSA (asymmetric) is used to send the symmetric key, and then the AES key is used for the actual data, because it is much faster.

```
RSA (asymmetric)  →  sends the AES key safely
AES (symmetric)   →  encrypts the data quickly
```

### Verifying Identity

Public key cryptography is also used to verify that the person you are talking to is who they say they are. This is achieved using digital signatures and certificates.

## Key Takeaways

- Use asymmetric encryption such as RSA to exchange a symmetric key, then use AES for the data because it is faster.
- Digital signatures and certificates verify identity.
