# CyberChef Basics — Practical

**Author:** Aatmik Mishra, B.Tech CSE student
**Platform:** TryHackMe (room: `cyberchefbasics`)

| Item | Detail |
|---|---|
| Lab | TryHackMe — CyberChef Basics (`cyberchefbasics`) |
| Tools | CyberChef (Recipe, Input, and Output panels) |
| Skills demonstrated | Indicator extraction from text, data encoding and decoding, recipe chaining, timestamp conversion |
| Result | 9 of 9 tasks completed. Extracted 1 email, 2 IP addresses, and 2 domains. |

## Objective

To learn the basic use of CyberChef. I practised extracting data from a block of text and converting data between common formats, such as binary, Base64, Base85, URL encoding, and UNIX timestamps.

## Tools Used

- CyberChef (gchq.github.io/CyberChef) — Recipe, Input, and Output panels
- TryHackMe lab text and task inputs

## What I Did

1. **Extracted an email address.** I loaded the lab text into the Input panel and added the "Extract email addresses" operation to the recipe. The output was `hidden@hotmail.com`.

   ![](../cyber-security-101/assets/Pasted%20image%2020260812112714.png)
   *Figure: "Extract email addresses" operation. Output: `hidden@hotmail.com`.*

2. **Extracted IP addresses.** Using the same lab text, I added the "Extract IP addresses" operation with the IPv4 option selected. The output listed two addresses: `102.20.11.232` and `10.10.2.10`.

   ![](../cyber-security-101/assets/Pasted%20image%2020260812112756.png)
   *Figure: "Extract IP addresses" operation with IPv4 selected. Output: `102.20.11.232` and `10.10.2.10`.*

3. **Extracted domains.** I then used the "Extract domains" operation on the same text. The output listed two domains: `TryHackMe.com` and `hotmail.com`.

   ![](../cyber-security-101/assets/Pasted%20image%2020260812112821.png)
   *Figure: "Extract domains" operation. Output: `TryHackMe.com` and `hotmail.com`.*

4. **Converted decimal to binary.** I built a two-step recipe: "From Decimal" followed by "To Binary" (byte length 1, space delimiter). Input `78` gave the binary output `1001110`.

   ![](../cyber-security-101/assets/Pasted%20image%2020260812113052.png)
   *Figure: Decimal `78` converted to binary `1001110`.*

5. **URL-encoded a link.** I used the "URL Encode" operation with "Encode all special chars" selected. The input `https://tryhackme.com/r/careers` became `https%3A%2F%2Ftryhackme%2Ecom%2Fr%2Fcareers`.

   ![](../cyber-security-101/assets/Pasted%20image%2020260812113348.png)
   *Figure: "URL Encode" operation applied to the TryHackMe careers URL.*

6. **Encoded text to Base64.** I used the "To Base64" operation on the input `Nice Room!`. The output was `TmljZSBSb29tIQ==`.

   ![](../cyber-security-101/assets/Pasted%20image%2020260812113626.png)
   *Figure: "To Base64" operation. `Nice Room!` encoded as `TmljZSBSb29tIQ==`.*

7. **URL-decoded a link.** I used the "URL Decode" operation, with "Treat '+' as space" selected, on `https%3A%2F%2Ftryhackme%2Ecom%2Fr%2Froom%2Fcyberchefbasics`. The output was the readable URL `https://tryhackme.com/r/room/cyberchefbasics`.

   ![](../cyber-security-101/assets/Pasted%20image%2020260812113701.png)
   *Figure: "URL Decode" operation. Output: `https://tryhackme.com/r/room/cyberchefbasics`.*

8. **Converted a UNIX timestamp.** I used the "From UNIX Timestamp" operation (units: seconds) on `1725151258`. The output was `Sun 1 September 2024 00:40:58 UTC`.

   ![](../cyber-security-101/assets/Pasted%20image%2020260812113746.png)
   *Figure: UNIX timestamp `1725151258` converted to a UTC date and time.*

9. **Decoded Base85 text.** I used the "From Base85" operation (alphabet `! - u`, "Remove non-alphabet chars" selected) on the input `<<+oue+DGm>Ap%u7`. The output was `This is fun!`.

   ![](../cyber-security-101/assets/Pasted%20image%2020260812113839.png)
   *Figure: "From Base85" operation. Output: `This is fun!`.*

## Findings

All 9 tasks produced the expected output. The extracted indicators were one email address (`hidden@hotmail.com`), two IPv4 addresses (`102.20.11.232` and `10.10.2.10` — one public, one private), and two domains (`TryHackMe.com` and `hotmail.com`). Every encoding task reversed cleanly with its matching decode operation. This confirms encoding is not encryption.

| Task | Input | Output |
| --- | --- | --- |
| Extract email addresses | Lab text | `hidden@hotmail.com` |
| Extract IP addresses (IPv4) | Lab text | `102.20.11.232`, `10.10.2.10` |
| Extract domains | Lab text | `TryHackMe.com`, `hotmail.com` |
| Decimal to binary | `78` | `1001110` |
| URL encode | `https://tryhackme.com/r/careers` | `https%3A%2F%2Ftryhackme%2Ecom%2Fr%2Fcareers` |
| To Base64 | `Nice Room!` | `TmljZSBSb29tIQ==` |
| URL decode | `https%3A%2F%2Ftryhackme%2Ecom%2Fr%2Froom%2Fcyberchefbasics` | `https://tryhackme.com/r/room/cyberchefbasics` |
| From UNIX timestamp | `1725151258` | `Sun 1 September 2024 00:40:58 UTC` |
| From Base85 | `<<+oue+DGm>Ap%u7` | `This is fun!` |

## Skills Demonstrated

- **Indicator extraction:** Pulled emails, IPv4 addresses, and domains out of a block of text with dedicated extract operations.
- **Encoding and decoding:** Base64, Base85, and URL encode/decode, including operation options such as "Encode all special chars" and "Treat '+' as space".
- **Recipe chaining:** Combined "From Decimal" and "To Binary" in one two-step recipe.
- **Timestamp analysis:** Converted UNIX epoch seconds (`1725151258`) to a readable UTC date and time.

## What I Learned

- CyberChef works in three parts: a recipe of operations, an input, and an output. Operations can be chained, as in the decimal-to-binary recipe.
- Extraction operations can pull emails, IP addresses, and domains out of a large block of text quickly. This is useful when checking logs or documents for indicators.
- Encoding formats such as Base64, Base85, and URL encoding only change how data looks. They do not protect the data, and anyone can reverse them with the matching decode operation.
- A UNIX timestamp is just a count of seconds. Converting it to a date and time makes log entries easier to read.

## Conclusion

I completed the basic CyberChef tasks on TryHackMe. I extracted an email address, two IP addresses, and two domains from the lab text, and I converted data between decimal, binary, Base64, Base85, URL encoding, and UNIX timestamp formats. CyberChef is a simple and fast tool for this kind of data handling during analysis.
