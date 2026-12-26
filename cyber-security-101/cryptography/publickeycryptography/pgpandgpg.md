# PGP and GPG

## Overview

**PGP** stands for Pretty Good Privacy. It is software that implements encryption for encrypting files, performing digital signing, and more. **GPG** (`gpg`) stands for GNU Privacy Guard. It is an open-source implementation of the OpenPGP standard.

GPG is commonly used with email. It is used to sign email messages and protect message integrity.

## Key Concepts

- **PGP** = Pretty Good Privacy
- **GPG** (`gpg`) = GNU Privacy Guard, a program that implements the OpenPGP standard

### Key Structure

A GPG key has a primary key and subkeys:

```
                 GPG KEY
                    │
             ┌──────┴──────┐
             │             │
          Primary        Subkey
             │             │
           [SC]           [E]
             │             │
       Sign/Certify      Encrypt
```

The primary key is used to sign and certify. The subkey is used to encrypt.

### User ID

When creating a key, you enter a real name and an email address. For example:

```
Real name: strategos
Email: strategos@tryhackme.thm
```

GPG then creates:

```
Strategos <strategos@tryhackme.thm>
```

This is called a **User ID (UID)**. It is information attached to the key to identify who the key is supposed to belong to.

## Practical Steps

- Import a key from a backup file:

  ```
  gpg --import backup.key
  ```

- Decrypt a message:

  ```
  gpg --decrypt confidential_message.gpg
  ```

## Key Takeaways

- PGP is Pretty Good Privacy. GPG is the open-source GNU Privacy Guard implementation of OpenPGP.
- A GPG key has a primary key for signing/certifying and a subkey for encryption.
- The User ID, such as `Strategos <strategos@tryhackme.thm>`, identifies who the key belongs to.
- Use `gpg --import` to import a key and `gpg --decrypt` to decrypt a message.
