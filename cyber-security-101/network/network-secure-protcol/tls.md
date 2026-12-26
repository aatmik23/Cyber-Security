# TLS (Transport Layer Security)

## Overview

Like SSL, its predecessor, TLS is a cryptographic protocol operating at the transport layer of the OSI model. It uses digital certificates so a client can be sure it is talking to the real server.

## Key Concepts

### The Identity Problem

When you open `https://google.com`, how do you know you are **really talking to Google** and not a hacker pretending to be Google? TLS solves this by using **digital certificates**.

### Certificate Authorities

A certificate is issued by a trusted organisation that verifies your identity. That organisation is called a **Certificate Authority (CA)**. Think of a CA like a government office issuing passports.

Examples of CAs include:

- Let's Encrypt
- DigiCert
- Sectigo

### Certificate Signing Request (CSR)

The server administrator creates a **Certificate Signing Request (CSR)** and submits it to a Certificate Authority. A CSR contains information like:

- Domain name
- Organization name
- Country
- Public key

The issued certificate then contains the owner, the public key, and the CA that signed it:

```text
Certificate

Owner:
example.com

Public Key:
ABC123XYZ

Signed by:
Let's Encrypt
```

The browser keeps a list of trusted certificate authorities. The Certificate Manager shows the authorities whose certificates are on file, each marked as Default Trust.

![Certificate Manager showing trusted certificate authorities](../../assets/Pasted%20image%2020260803233834.png)

*Figure: Certificate Manager, Authorities tab, listing trusted certificate authorities with Default Trust.*

## Key Takeaways

- TLS proves the server's identity with a digital certificate.
- A CA verifies the identity and signs the certificate, like a government office issuing a passport.
- The process starts when the server administrator creates a CSR and submits it to the CA.
