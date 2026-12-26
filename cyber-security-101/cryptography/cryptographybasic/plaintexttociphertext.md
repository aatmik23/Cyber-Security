# From Plaintext to Ciphertext

## Overview

A cipher is an algorithm that converts plaintext into ciphertext, and ciphertext back into plaintext.

## Key Concepts

- **Plaintext** is the original, readable message.
- **Ciphertext** is the encrypted message. It cannot be read without the key.
- A **key** is a string of bits that the cipher uses to encrypt or decrypt data.

### Encryption

The sender gives the plaintext and the key to the encryption function. The output is the ciphertext.

![](../../assets/Pasted%20image%2020260806210417.png)

*Figure: Encryption — the sender's plaintext and a key go into the Encrypt box, and ciphertext comes out.*

### Decryption

The recipient gives the ciphertext and the key to the decryption function. The output is the original plaintext.

```
ciphertext + key → decryption function → plaintext
```

![](../../assets/Pasted%20image%2020260806210519.png)

*Figure: Decryption — ciphertext and a key go into the Decrypt box, and plaintext comes out for the recipient.*

## Key Takeaways

- A cipher converts plaintext to ciphertext and back again.
- Encryption needs the plaintext and a key. Decryption needs the ciphertext and a key.
- The key is a string of bits used by the cipher.
