# Digital Signatures and Certificates

## Overview

Proving the authenticity of files means we know who created or modified them. Digital signatures provide this proof using asymmetric cryptography.

## Key Concepts

With asymmetric cryptography, you produce a signature with your **private key**. The signature can be verified using your **public key**. Only the owner of the private key could have produced the signature, so a valid signature proves authenticity.

The diagram shows this with Bob and Alice. Bob encrypts with Bob's private key. Alice decrypts with Bob's public key. If the decryption works with Bob's public key, the message must have come from Bob.

![](../../assets/Pasted%20image%2020260807133719.png)

*Figure: Bob encrypts with his private key, and Alice decrypts with Bob's public key to confirm the message came from Bob.*

This is the opposite direction from normal encryption, where you encrypt with the recipient's public key and they decrypt with their private key.

## Key Takeaways

- A digital signature is produced with the signer's private key.
- Anyone can verify it with the signer's public key.
- Signatures prove authenticity: who created or modified the file.
