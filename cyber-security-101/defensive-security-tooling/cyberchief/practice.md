# CyberChef Operations Practice

## Overview

This note covers common CyberChef operation groups. It also shows how to convert text to Base64 by hand.

## Key Concepts

### Extractors

| Operation | Description |
| --- | --- |
| Extract IP addresses | Extracts all IPv4 and IPv6 addresses. |
| Extract URLs | Extracts Uniform Resource Locators (URLs) from the input. The protocol is required. Otherwise, there will be far too many false positives. |
| Extract email addresses | Extracts all email addresses from the input. |

### Date and Time

| Operation | Description |
| --- | --- |
| From UNIX Timestamp | Converts a UNIX timestamp to a datetime string. |
| To UNIX Timestamp | Parses a datetime string in UTC and returns the corresponding UNIX timestamp. |

A UNIX timestamp is a 32-bit value. It represents the number of seconds since January 1, 1970 UTC (the UNIX epoch).

For example, to convert **Fri Sep 6 20:30:22 +04 2024** into a UNIX timestamp, use the operation `To UNIX Timestamp`. The result is `1725654622`. To convert it back to a readable format, use `From UNIX Timestamp`.

### Data Format

| Operation | Description | Example |
| --- | --- | --- |
| From Base64 | Decodes data from an ASCII Base64 string back into its raw format. | `V2VsY29tZSB0byB0cnloYWNrbWUh` becomes `Welcome to tryhackme!` |
| URL Decode | Converts URI/URL percent-encoded characters back to their raw values. | `https%3A%2F%2Fgchq%2Egithub%2Eio%2FCyberChef%2F` becomes `https://gchq.github.io/CyberChef/` |
| From Base85 | Base85 is a notation for encoding arbitrary byte data. It is usually more efficient than Base64. This operation decodes data from an ASCII string, with an alphabet of your choosing. Presets are included. | `BOu!rD]j7BEbo7` becomes `hello world` |
| From Base58 | Base58 is a notation for encoding arbitrary byte data. It differs from Base64 by removing characters that are easily misread (l, I, 0, and O). This improves human readability. | `AXLU7qR` becomes `Thm58` |
| To Base62 | Base62 is a notation for encoding arbitrary byte data using a restricted set of symbols. Humans can use these symbols conveniently, and computers can process them. The high number base results in shorter strings than with the decimal or hexadecimal system. | `Thm62` becomes `6NiRkOY` |

Base64, Base85, Base58, and Base62 are known as **base encodings**.

### URL Encoding

| Character | From UTF-8 |
| --- | --- |
| `:` | `%3A` |
| `/` | `%2F` |
| `.` | `%2E` |
| `=` | `%3D` |
| `#` | `%23` |

## Practical Steps / Commands

### Convert to Binary and Merge (Manually)

First, look up each letter in the ASCII table. A small part of the table is shown here.

| Decimal | Binary | Symbol | Decimal | Binary | Symbol |
| --- | --- | --- | --- | --- | --- |
| 65 | 01000001 | A | 78 | 01001110 | N |
| 66 | 01000010 | B | 79 | 01001111 | O |
| 67 | 01000011 | C | 80 | 01010000 | P |
| 68 | 01000100 | D | 81 | 01010001 | Q |
| 69 | 01000101 | E | 82 | 01010010 | R |
| 70 | 01000110 | F | 83 | 01010011 | S |
| 71 | 01000111 | G | 84 | 01010100 | T |
| 72 | 01001000 | H | 85 | 01010101 | U |
| 73 | 01001001 | I | 86 | 01010110 | V |
| 74 | 01001010 | J | 87 | 01010111 | W |
| 75 | 01001011 | K | 88 | 01011000 | X |
| 76 | 01001100 | L | 89 | 01011001 | Y |
| 77 | 01001101 | M | 90 | 01011010 | Z |

Based on the table, **T = 01010100**, **H = 01001000**, and **M = 01001101**.

Next, join these binary values. Make sure the result has 24 characters. You should have `010101000100100001001101`.

Separate `010101000100100001001101` into groups of 6 characters. You should have `010101`, `000100`, `100001`, and `001101`.

| Binary | Decimal (Base 10) |
| --- | --- |
| 010101 | 21 |
| 000100 | 4 |
| 100001 | 33 |
| 001101 | 13 |

### Convert to Base64 (Manually)

Now take the numbers from the previous step: `21`, `4`, `33`, and `13`. Look for the matching characters in the Base64 index table below.

| Index | Character | Index | Character | Index | Character |
| --- | --- | --- | --- | --- | --- |
| 0 | **A** | 26 | **a** | 52 | **0** |
| 1 | **B** | 27 | **b** | 53 | **1** |
| 2 | **C** | 28 | **c** | 54 | **2** |
| 3 | **D** | 29 | **d** | 55 | **3** |
| 4 | **E** | 30 | **e** | 56 | **4** |
| 5 | **F** | 31 | **f** | 57 | **5** |
| 6 | **G** | 32 | **g** | 58 | **6** |
| 7 | **H** | 33 | **h** | 59 | **7** |
| 8 | **I** | 34 | **i** | 60 | **8** |
| 9 | **J** | 35 | **j** | 61 | **9** |
| 10 | **K** | 36 | **k** | 62 | **+** |
| 11 | **L** | 37 | **l** | 63 | **/** |
| 12 | **M** | 38 | **m** |  |  |
| 13 | **N** | 39 | **n** |  |  |
| 14 | **O** | 40 | **o** |  |  |
| 15 | **P** | 41 | **p** |  |  |
| 16 | **Q** | 42 | **q** |  |  |
| 17 | **R** | 43 | **r** |  |  |
| 18 | **S** | 44 | **s** |  |  |
| 19 | **T** | 45 | **t** |  |  |
| 20 | **U** | 46 | **u** |  |  |
| 21 | **V** | 47 | **v** |  |  |
| 22 | **W** | 48 | **w** |  |  |
| 23 | **X** | 49 | **x** |  |  |
| 24 | **Y** | 50 | **y** |  |  |
| 25 | **Z** | 51 | **z** |  |  |

So 21 = **V**, 4 = **E**, 33 = **h**, and 13 = **N**. The text `THM` becomes `VEhN` in Base64.

## Key Takeaways

- Extractors pull IP addresses, URLs, and email addresses out of input.
- UNIX timestamps count seconds since January 1, 1970 UTC.
- Manual Base64 conversion has three steps: letters to binary, binary to 6-bit groups, then groups to Base64 characters.
