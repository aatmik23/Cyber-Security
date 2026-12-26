# Historical Ciphers: The Caesar Cipher

## Overview

The **Caesar cipher** is one of the simplest encryption methods. It is a historical cipher. It works by shifting each letter of the alphabet by the same number of positions.

## Key Concepts

- Every letter is moved forward by a fixed number of places. This number is the shift.
- The same shift is used for the whole message.
- To decrypt, the letters are shifted back by the same number of places.

## Practical Example

### Example: Shift = 3

Plaintext:

```
HELLO
```

Move every letter **3 places forward**:

- H → I → J → **K**
- E → F → G → **H**
- L → M → N → **O**
- L → **O**
- O → P → Q → **R**

So `HELLO` becomes `KHOOR` with a shift of 3.

## Key Takeaways

- The Caesar cipher shifts every letter by the same number of positions.
- With a shift of 3, `HELLO` encrypts to `KHOOR`.
- It is simple to understand, which is why it is a good first cipher to study.
