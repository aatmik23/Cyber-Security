# SSH Keys and Authentication

## Overview

SSH uses public key cryptography to verify and authenticate the client. The client proves it holds the private key, and the server checks the proof against the public key it has stored.

## Key Concepts

### How SSH Key Authentication Works

- You have the private key. The server has your public key.
- The server sends a challenge.
- You solve the challenge with your private key, creating a cryptographic proof.
- The server verifies the proof. This proves you are the authentic user.

The private key stays on your device. The public key stays on the server. For a new device, you generate a new key pair on that device and add its public key to the server, and then the new device can SSH in.

Key files are usually stored as:

```
~/.ssh/id_rsa       → private key
~/.ssh/id_rsa.pub   → public key
```

### Passphrases

A private key can be protected with a passphrase:

```
private key → encrypted with passphrase → protected private key
```

SSH keys can be RSA keys, and you can choose which algorithm to generate and whether to set a passphrase. The `ssh-keygen` program is usually used to generate a key pair.

Using tools like John the Ripper, you can attack an encrypted SSH key to attempt to find the passphrase. This shows the importance of using a complex passphrase and keeping your private key private.

### Key Types

From `man ssh-keygen`:

```shell-session
man ssh-keygen
[...]
-t dsa | ecdsa | ecdsa-sk | ed25519 | ed25519-sk | rsa
Specifies the type of key to create. The possible values are "dsa", "ecdsa", "ecdsa-sk", "ed25519", "ed25519-sk", or "rsa".
[...]
```

- **DSA (Digital Signature Algorithm)** is a public-key cryptography algorithm specifically designed for digital signatures.
- **ECDSA (Elliptic Curve Digital Signature Algorithm)** is a variant of DSA that uses elliptic curve cryptography to provide smaller key sizes for equivalent security.
- **ECDSA-SK (ECDSA with Security Key)** is an extension of ECDSA. It incorporates hardware-based security keys for enhanced private key protection.
- **Ed25519** is a public-key signature system using EdDSA (Edwards-curve Digital Signature Algorithm) with Curve25519. The Ed25519 algorithm is used for digital signature generation and verification.
- **Ed25519-SK (Ed25519 with Security Key)** is a variant of Ed25519. Similar to ECDSA-SK, it uses a hardware-based security key for improved private key protection.

## Practical Steps

### Generate a Key Pair

```
ssh-keygen -t ed25519
```

Example output:

```shell-session
root@TryHackMe# ssh-keygen -t ed25519
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/strategos/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/strategos/.ssh/id_ed25519
Your public key has been saved in /home/strategos/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:4S4DQvRfp52UuNwg++ strategos@g5000
The key's random art image is:
+--[ED25519 256]--+
|  .       +XXB.  |
| . .     . oBBo  |
|  . . . = + o=o  |
| .   . * X .o.E  |
|  . . o S +  o . |
|   . . o .. + o  |
|      o +. + o   |
|       +. .      |
|        ..       |
+----[SHA256]-----+
```

### Copy the Public Key to the Server

You **keep the private key on your own computer**. You copy only the public key to the remote machine:

```
ssh-copy-id user@remote-machine
```

```
YOUR MACHINE                  REMOTE MACHINE
─────────────                 ──────────────
private key                   authorized_keys
     │                              ↑
     │                              │
     └────── public key ────────────┘
```

The private key **never needs to be placed on the remote machine**. On the server, the public keys are stored in the `authorized_keys` file, which can hold keys for several users:

```
authorized_keys
        │
        ├── Bob's public key
        ├── Alice's public key
        └── Admin's public key
```

### Protect the Private Key File

Set strict permissions on the private key file:

```
chmod 600 privateKeyFile
```

`600` means:

```
Owner:  read + write
Group:  nothing
Others: nothing
```

### Use a Specific Private Key

To log in with a specific private key file:

```
ssh -i privateKeyFile user@host
```

## Key Takeaways

- SSH authentication proves you hold the private key. The server verifies the proof with your public key.
- The private key stays on your device, protected by a passphrase and `chmod 600` permissions. Only the public key goes to the server, into `authorized_keys`.
- Generate keys with `ssh-keygen`, for example `ssh-keygen -t ed25519`. Other types include DSA, ECDSA, and RSA.
- Copy the public key with `ssh-copy-id`, and log in with a chosen key using `ssh -i`.
