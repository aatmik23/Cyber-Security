# Cryptographic Failures

## Objective

Understand how weak cryptography exposes sensitive data, and decrypt a confidential document in the lab application.

Cryptographic failures happen when encryption is used incorrectly or not at all. Examples are weak algorithms, hard-coded keys, poor key handling, and unencrypted sensitive data. These flaws let attackers access information that should be private.

## Tools Used

- Web browser (page source)
- Linux terminal
- `base64`
- OpenSSL (`openssl`)

## What I Did

1. I reviewed the common patterns of cryptographic failure. These include deprecated or weak algorithms such as MD5, SHA-1, or ECB mode, hard-coded secrets in code or configuration, and poor key rotation or management. They also include sensitive data that is not encrypted at rest or in transit, self-signed or invalid TLS certificates, and AI/ML systems that handle model parameters or sensitive inputs without proper secret handling.

![Common patterns of cryptographic failure](../../assets/Pasted%20image%2020260823112205.png)

*Figure: Common patterns of cryptographic failure, including weak algorithms and hard-coded secrets.*

2. I reviewed how to prevent these failures. The guidance is to use strong, modern algorithms such as AES-GCM or ChaCha20-Poly1305, or enforce TLS 1.3 with valid certificates. Keys should be kept in a secure key management service such as Azure Key Vault, AWS KMS, or HashiCorp Vault. Secrets and keys should be rotated regularly, following defined crypto periods. Key lifecycle policies should be documented and enforced, and a complete inventory of certificates, keys, and their owners should be maintained. AI models and automation agents must never expose unencrypted secrets or sensitive data.

![How to prevent cryptographic failures](../../assets/Pasted%20image%2020260823112217.png)

*Figure: Prevention guidance, including modern algorithms and secure key management services.*

3. I opened the lab's Secure Document Viewer. The page showed an encrypted confidential document. It said only authorised personnel can access the decryption key, and that the decryption feature was currently unavailable.

![Secure Document Viewer showing an encrypted document](../../assets/Pasted%20image%2020260823115156.png)

*Figure: The Secure Document Viewer and its Base64-encoded encrypted document.*

4. I looked for the client-side decryption code. The browser address bar showed the file `decrypt.js` being viewed as page source.

![Viewing the decrypt.js file source](../../assets/Pasted%20image%2020260823115232.png)

*Figure: Viewing the source of the application's `decrypt.js` file.*

5. In that file, I found the configuration. The secret key and encryption mode were hard-coded in the JavaScript:

```javascript
const SECRET_KEY = "my-secret-key-16";
const ENCRYPTION_MODE = "ECB";
const KEY_SIZE = 128;
```

![Hard-coded secret key and ECB mode in decrypt.js](../../assets/Pasted%20image%2020260823115213.png)

*Figure: The hard-coded secret key, ECB mode, and 128-bit key size in the client-side code.*

6. I copied the encrypted document from the page and decoded it from Base64 into a binary file:

```bash
echo 'Nzd42HZGgUIUlpILZRv0jeIXp1WtCErwR+j/w/lnKbmug31opX0BWy+pwK92rkhjwdf94mgHfLtF26X6B3pe2fhHXzIGnnvVruH7683KwvzZ6+QKybFWaedAEtknYkhe' | base64 -d > encrypted.bin
file encrypted.bin
```

![Decoding the encrypted document from Base64](../../assets/Pasted%20image%2020260823115302.png)

*Figure: Decoding the encrypted document from Base64 into `encrypted.bin`.*

7. I decrypted the file with OpenSSL. I used AES-128 in ECB mode and the hard-coded key found in the JavaScript. Then I read the decrypted text:

```bash
openssl enc -d -aes-128-ecb -in encrypted.bin -K "$(echo -n 'my-secret-key-16' | xxd -p)" -out decrypted.txt
cat decrypted.txt
```

![Decrypting the document with OpenSSL](../../assets/Pasted%20image%2020260823115327.png)

*Figure: Decrypting the document with OpenSSL using the hard-coded key, revealing the confidential contents and flag.*

## Findings

- The application used ECB mode, which is listed as a weak choice in the common patterns.
- The secret key was hard-coded in client-side JavaScript. Anyone who could view the page source could read the key.
- With the key and the encrypted document, the confidential text could be decrypted outside the application. The decrypted text contained the admin password and the lab flag.

## What I Learned

- Encryption does not protect data if the key is exposed with the ciphertext.
- Secrets must never be hard-coded in code that is sent to the client.
- Weak modes such as ECB should be replaced with strong, modern algorithms, and keys should be managed and rotated properly.

## Conclusion

This lab showed a clear cryptographic failure. A hard-coded key and ECB mode made the encrypted document easy to decrypt once the client-side code was inspected.
