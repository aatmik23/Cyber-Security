# CyberChef Basics

## Overview

CyberChef is a tool for working with data. Tasks range from simple encodings, such as XOR or **Base64**, to complex operations, such as **AES encryption** or **RSA decryption**.

CyberChef works with **recipes**. A recipe is a series of operations executed in order.

CyberChef is available at: https://gchq.github.io/CyberChef/

## Key Concepts

CyberChef consists of four areas:

1. Operations
2. Recipe
3. Input
4. Output

![CyberChef interface with four areas](../../assets/Pasted%20image%2020260812110951.png)

*Figure: The CyberChef interface. Area 1 is Operations, area 2 is Recipe, area 3 is Input, and area 4 is Output.*

### The Operations Area

| Operation | Description | Example |
| --- | --- | --- |
| From Morse Code | Translates Morse code into uppercase alphanumeric characters. | `- .... .-. . .- - ...` becomes `THREATS` with the default parameters. |
| URL Encode | Encodes problematic characters into percent-encoding, a format supported by URIs/URLs. | `https://tryhackme.com/r/room/cyberchefbasics` becomes `https%3A%2F%2Ftryhackme%2Ecom%2Fr%2Froom%2Fcyberchefbasics` with the parameter "Encode all special chars". |
| To Base64 | Encodes raw data into an ASCII Base64 string. | `This is fun!` becomes `VGhpcyBpcyBmdW4h`. |
| To Hex | Converts the input string to hexadecimal bytes, separated by the specified delimiter. | `This Hex conversion is awesome!` becomes `54 68 69 73 20 48 65 78 20 63 6f 6e 76 65 72 73 69 6f 6e 20 69 73 20 61 77 65 73 6f 6d 65 21`. |
| To Decimal | Converts the input data to an ordinal integer array. | `This Decimal conversion is awesome!` becomes `84 104 105 115 32 68 101 99 105 109 97 108 32 99 111 110 118 101 114 115 105 111 110 32 105 115 32 97 119 101 115 111 109 101 33`. |
| ROT13 | A simple Caesar substitution cipher. It rotates alphabet characters by the specified amount (default 13). | `Digital Forensics and Incident Response` becomes `Qvtvgny Sberafvpf naq Vapvqrag Erfcbafr`. |

### The Recipe Area

- **Save recipe:** Save the selected operations.
- **Load recipe:** Load a previously saved recipe.
- **Clear Recipe:** Clear the chosen recipe during use.

### The Input Area

- **Open file as input:** Upload a file as the input value.

![Open file as input option under the Input Area](https://cdn-images.tryhackme.com/user-uploads/6645aa8c024f7893371eb7ac/room-content/6645aa8c024f7893371eb7ac-1728731934210.png)

*Figure: The "Open file as input" option under the Input area.*

- **Clear input and output:** Clear the input values and the corresponding output value.
- **Reset pane layout:** Bring the interface back to its default window sizes.

## Key Takeaways

- A recipe is a list of operations. CyberChef runs them in order.
- Pick operations from the Operations area. Put data in Input. Read the result in Output.
- Recipes can be saved and loaded again later.
