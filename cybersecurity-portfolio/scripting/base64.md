# Repeated Base64 Decoding

| Item | Details |
| --- | --- |
| Lab | Decoding a file that was Base64-encoded 50 times |
| Tools | Python (`base64` module), Bash (`base64` command) |
| Skills demonstrated | Reading a file in Python, looping a decode operation, decoding Base64 in Bash with and without intermediate files |

## Objective

Decode a text file that had been Base64-encoded many times. The same decode step had to run again and again until the plain text came out.

## Tools Used

- Python with the built-in `base64` module
- Bash with the `base64 -d` command

## What I Did

1. Wrote a Python script that opens the encoded file, reads its contents, and runs `base64.b64decode()` on the data 50 times in a loop.
2. Printed the final result decoded as UTF-8 text.

![Python script that Base64-decodes a file 50 times in a loop](../../cyber-security-101/assets/Pasted%20image%2020260817135125.png)

*Figure: The Python script. It opens `/home/aatmik/Downloads/b64_1550406728131.txt`, reads the data, runs `data = base64.b64decode(data)` inside `for _ in range(50)`, and prints `data.decode("utf-8")`.*

The script from the screenshot:

```python
import base64

file = open("/home/aatmik/Downloads/b64_1550406728131.txt", "r")
data = file.read()

for _ in range(50):
    data = base64.b64decode(data)

print(data.decode("utf-8"))
```

3. Also noted two Bash ways to do the same job. The first decodes once into `decoded.txt`, then loops 49 more times using a temporary file. The second keeps the data in a variable, so no intermediate files are created.

![Two Bash scripts for repeated Base64 decoding, with and without intermediate files](../../cyber-security-101/assets/Pasted%20image%2020260817135510.png)

*Figure: Two Bash versions. The first runs `cat file.txt | base64 -d > decoded.txt`, then loops `for i in {1..49}` decoding `decoded.txt` into `temp.txt` and moving it back, then prints `decoded.txt`. The second, simpler version stores the data in a variable and loops `for i in {1..50}` with `data=$(echo "$data" | base64 -d)`, then echoes the result.*

The Bash versions from the screenshot:

```bash
#!/bin/bash

cat file.txt | base64 -d > decoded.txt

for i in {1..49}; do
    base64 -d decoded.txt > temp.txt
    mv temp.txt decoded.txt
done

cat decoded.txt
```

Or more simply, without creating intermediate files:

```bash
#!/bin/bash

data=$(cat file.txt)

for i in {1..50}; do
    data=$(echo "$data" | base64 -d)
done

echo "$data"
```

## Findings

- The data was encoded 50 times, so one decode was not enough. The decode step had to run 50 times in total.
- In Bash, the first version decodes once before the loop, so its loop only needs 49 more rounds (`{1..49}`). The variable version does all 50 rounds inside the loop (`{1..50}`).
- The screenshots show the scripts only. The final decoded text is not shown in the notes, so it is not recorded here.

## Skills Demonstrated

- Using Python's `base64` module in a loop.
- Reading file contents and decoding bytes to UTF-8 text.
- Using `base64 -d` in Bash, with temporary files and with a shell variable.

## What I Learned

- Repeated encoding needs repeated decoding — the same number of rounds in reverse.
- A loop is the right tool when the same step must run many times.
- Keeping data in a variable avoids creating intermediate files.

## Conclusion

A short Python loop decoded the file 50 times to recover the plain text. The same result can be reached in Bash, either with a temporary file or with a variable. The final decoded output was not captured in the screenshots.
