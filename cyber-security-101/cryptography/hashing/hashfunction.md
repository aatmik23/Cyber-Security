# Hash Functions

## Overview

A hash function takes input data of any size and creates a summary, or **digest**, of that data. The output always has a fixed size, no matter how large the input is.

## Key Concepts

### Common Hash Algorithms

Common hash algorithms are:

- MD5 (Message-Digest Algorithm 5)
- SHA1 (Secure Hash Algorithm 1)
- SHA-256 (Secure Hash Algorithm 256)

### Hash Output Format

Hash digests are commonly shown in base64 or hexadecimal encoding. The commands `md5sum`, `sha1sum`, `sha256sum`, and `sha512sum` produce their outputs in hexadecimal format. In hexadecimal format, each raw byte is printed as two hexadecimal digits.

### Hash Collisions

A hash collision is when two different inputs give the same output. The number of possible inputs is practically unlimited, but the number of possible outputs is limited. This leads to the pigeonhole effect.

The **pigeonhole effect** states that if the number of items (pigeons) is more than the number of containers (pigeonholes), some containers must hold more than one item. In the same way, some inputs must share the same hash output.

MD5 and SHA1 have been attacked and are now considered insecure, because hash collisions can be engineered for them.

## Practical Steps

In the `Hashing-Basics/Task-2` folder, I hashed two text files with three different algorithms:

```
md5sum *.txt
sha1sum *.txt
sha256sum *.txt
```

Each command printed a different digest for `file1.txt` and `file2.txt`. The MD5 digests were the shortest, the SHA1 digests were longer, and the SHA-256 digests were the longest. The terminal also showed `sha224sum` as an available command when I typed `sha2` and pressed Tab.

![](../../assets/Pasted%20image%2020260807223737.png)

*Figure: Running `md5sum`, `sha1sum`, and `sha256sum` on `file1.txt` and `file2.txt` gives a different fixed-size digest for each file and algorithm.*

I also checked how many possible values one byte can have, using Python:

```
>>> 2**8
256
```

One byte has 256 possible values. This is the same idea behind hash output limits: a fixed number of bytes means a fixed number of possible outputs.

![](../../assets/Pasted%20image%2020260807224705.png)

*Figure: In Python, `2**8` gives 256, the number of possible values in one byte.*

## Key Takeaways

- A hash function turns input of any size into a fixed-size digest.
- `md5sum`, `sha1sum`, `sha256sum`, and `sha512sum` print digests in hexadecimal.
- A collision is when two inputs produce the same digest. Collisions must exist because inputs are unlimited but outputs are not.
- MD5 and SHA1 are considered insecure because collisions can be engineered.
