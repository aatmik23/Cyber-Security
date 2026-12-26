# CyberChef Practical

## Objective

Use CyberChef operations on sample inputs. Extract hidden values from a text file. Then practise encoding, decoding, and time conversion operations.

## Tools Used

- CyberChef (https://gchq.github.io/CyberChef/)

## What I Did

1. I put the sample text in the Input area. I used the **Extract email addresses** operation.

![Extract email addresses operation](../../assets/Pasted%20image%2020260812112714.png)

*Figure: Extract email addresses on the sample text. The output is hidden@hotmail.com.*

2. I used the **Extract IP addresses** operation on the same text. The IPv4 option was selected.

![Extract IP addresses operation](../../assets/Pasted%20image%2020260812112756.png)

*Figure: Extract IP addresses with IPv4 selected. The output shows 102.20.11.232 and 10.10.2.10.*

3. I used the **Extract domains** operation on the same text.

![Extract domains operation](../../assets/Pasted%20image%2020260812112821.png)

*Figure: Extract domains on the sample text. The output shows TryHackMe.com and hotmail.com.*

4. I used **From Decimal** and then **To Binary**. The input was `78`. The delimiter was a space. The byte length was 1.

![From Decimal and To Binary operations](../../assets/Pasted%20image%2020260812113052.png)

*Figure: From Decimal followed by To Binary. Input 78 gives the output 1001110.*

5. I used **URL Encode** with "Encode all special chars" selected. The input was `https://tryhackme.com/r/careers`.

![URL Encode operation](../../assets/Pasted%20image%2020260812113348.png)

*Figure: URL Encode with all special characters encoded. The output is https%3A%2F%2Ftryhackme%2Ecom%2Fr%2Fcareers.*

6. I used **To Base64**. The input was `Nice Room!`.

![To Base64 operation](../../assets/Pasted%20image%2020260812113626.png)

*Figure: To Base64 on "Nice Room!". The output is TmljZSBSb29tIQ==.*

7. I used **URL Decode** with "Treat '+' as space" selected.

![URL Decode operation](../../assets/Pasted%20image%2020260812113701.png)

*Figure: URL Decode. The encoded input gives https://tryhackme.com/r/room/cyberchefbasics.*

8. I used **From UNIX Timestamp**. The unit was seconds. The input was `1725151258`.

![From UNIX Timestamp operation](../../assets/Pasted%20image%2020260812113746.png)

*Figure: From UNIX Timestamp in seconds. Input 1725151258 gives Sun 1 September 2024 00:40:58 UTC.*

9. I used **From Base85**. The alphabet was `! - u`. "Remove non-alphabet chars" was selected.

![From Base85 operation](../../assets/Pasted%20image%2020260812113839.png)

*Figure: From Base85. The input <+oue+DGm>Ap%u7 gives the output "This is fun!".*

## Findings

- The sample text contained the email address `hidden@hotmail.com`.
- The sample text contained the IP addresses `102.20.11.232` and `10.10.2.10`.
- The sample text contained the domains `TryHackMe.com` and `hotmail.com`.
- Decimal `78` converted to binary `1001110`.
- `Nice Room!` encoded to Base64 as `TmljZSBSb29tIQ==`.
- The UNIX timestamp `1725151258` is Sun 1 September 2024 00:40:58 UTC.
- The Base85 input decoded to `This is fun!`.

## What I Learned

- Extractor operations can pull emails, IP addresses, and domains out of a large text.
- Operations can be chained in one recipe, such as From Decimal and then To Binary.
- The same tool can encode and decode. URL Encode and URL Decode are opposite operations.

## Conclusion

CyberChef handled extraction, encoding, decoding, and timestamp conversion in one place. Each recipe was short. The output was easy to check against the input.
