# Hashing for Integrity, HMACs, and Encoding

## Overview

Hashing is used to check integrity: whether data has changed. This note covers HMACs, which add a secret key to hashing, and encoding, which is often confused with hashing and encryption.

## Key Concepts

### HMACs

**HMAC (Keyed-Hash Message Authentication Code)** is a type of message authentication code (MAC). It uses a cryptographic hash function together with a secret key to verify the authenticity and integrity of data.

| Method | Secret key? | Main purpose |
| --- | --- | --- |
| SHA-256 | No | Detect changes |
| HMAC-SHA256 | Yes | Detect changes + authenticate someone who knows the key |
| Digital signature | Private/public keys | Detect changes + authenticate signer |

Inside HMAC, the key is combined with two pads. First, `key ⊕ ipad` is hashed together with the text. Then `key ⊕ opad` is hashed together with that hash output. The final output is the HMAC.

![](../../assets/Pasted%20image%2020260808125653.png)

*Figure: HMAC structure — `key ⊕ ipad` with the text goes through a hash function, then `key ⊕ opad` with that output goes through a hash function again to produce the HMAC.*

### Checking a File Hash

To check a downloaded file, I ran `sha256sum` on `libgcrypt-1.11.0.tar.bz2` in the `Hashing-Basics/Task-7` folder:

```
sha256sum libgcrypt-1.11.0.tar.bz2
```

The output hash was:

```
09120c9867ce7f2081d6aaa1775386b98c2f2f246135761aae47d81f58685b9c
```

This hash can be compared with the expected hash to confirm the file is unchanged.

![](../../assets/Pasted%20image%2020260808125942.png)

*Figure: `sha256sum libgcrypt-1.11.0.tar.bz2` prints the file's SHA-256 hash for an integrity check.*

### Encoding

**Encoding** converts data from one form to another to make it compatible with a specific system. ASCII, UTF-8, UTF-16, UTF-32, ISO-8859-1, and Windows-1252 are valid encoding methods for the English language. UTF-8, UTF-16, and UTF-32 are Unicode encodings, so they can represent characters from other languages, such as Arabic and Japanese.

- **ASCII** — mainly English characters
- **UTF-8** — supports English, Arabic, Japanese, and almost all languages
- **UTF-16 / UTF-32** — other Unicode formats
- **ISO-8859-1** — Western European characters
- **Windows-1252** — Windows character encoding

### Base64 and Base32

Base64 and Base32 are different from character encodings. They are not designed for a particular language. They convert **binary data into printable characters**.

For example:

```
Hello
```

Base64 encoding gives:

```
SGVsbG8=
```

And decoding reverses it:

```
SGVsbG8= → Hello
```

## Practical Steps

In the `Hashing-Basics/Task-8` folder, I worked with a file called `decode-this.txt`:

```
base64 decode-this.txt
cat decode-this.txt
base64 -d decode-this.txt
```

The file contained `RU5jb2RlREVjb2RlCg==`. Encoding the file again gave `UlU1amIyUmxSRVZqYjJSbENnPT0K`. Decoding it with `base64 -d` gave the readable text `ENcodeDEcode`.

![](../../assets/Pasted%20image%2020260808130625.png)

*Figure: Encoding and decoding `decode-this.txt` with `base64`; `base64 -d` reveals the text `ENcodeDEcode`.*

## Key Takeaways

- A plain hash detects changes. HMAC also authenticates whoever knows the secret key.
- HMAC hashes twice: once with `key ⊕ ipad` and the text, and once with `key ⊕ opad` and the first output.
- `sha256sum` on a file lets you compare its hash against the expected value.
- Encoding changes the form of data for compatibility. Base64 converts binary data to printable characters and can be reversed by decoding.
