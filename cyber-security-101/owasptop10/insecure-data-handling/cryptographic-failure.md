# Cryptographic Failure

## Objective

Understand how weak protection of sensitive data leads to exposure, and decode a protected message in the lab.

Cryptographic failures happen when sensitive data is not adequately protected. This can be because of a lack of encryption, a faulty implementation, or insufficient security measures. Examples include storing passwords without hashing, using outdated or weak algorithms such as SHA1, exposing encryption keys, and failing to secure data during transmission.

## Tools Used

- CyberChef (Recipe, Input, and Output panels)

## What I Did

1. I placed the encoded value from the lab into the CyberChef Input panel.
2. I built a recipe with two operations. The first operation was **From Base64**, using the `A-Za-z0-9+/=` alphabet, with "Remove non-alphabet chars" selected. The second operation was **XOR**, with the key `KEY1` in UTF8 and the Standard scheme.
3. I read the decoded result in the Output panel. It revealed a password reset link for an internal site, including its reset token.

![CyberChef recipe decoding a message with Base64 and XOR](../../assets/Pasted%20image%2020260823135636.png)

*Figure: The CyberChef recipe using From Base64 and XOR with the key `KEY1`, revealing a password reset link in the output.*

## Findings

- The sensitive value was only encoded and XORed with a short key. This is not strong protection.
- Decoding it took two simple steps and revealed a password reset link with its token.
- Anyone who obtained the encoded value could recover the same link.

## What I Learned

- Encoding is not encryption. Base64 only changes the format of data.
- A short XOR key gives weak protection for sensitive data.
- Passwords must be hashed, keys must be protected, and data must be secured in transmission with strong algorithms.

## Conclusion

This exercise showed how weak cryptographic protection fails in practice. Sensitive data needs real encryption and proper key handling, not encoding and a short key.
