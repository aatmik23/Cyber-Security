# Encrypted Server Chitchat

| Item | Details |
| --- | --- |
| Lab | Talking to an encrypted UDP server and decrypting its flags with AES-GCM |
| Tools | Python (`socket` module, AES-GCM via `AESGCM`), `nano` editor |
| Skills demonstrated | UDP socket scripting, following a server protocol step by step, receiving many packets in a loop, splitting ciphertext and authentication tag, AES-GCM decryption |

## Objective

Talk to a "super secret" server over UDP. Follow its instructions to receive the encryption key, the IV, and a set of encrypted flags. Then decrypt the flags and find the one whose SHA256 checksum matches the checksum the server gave.

## Tools Used

- Python with the built-in `socket` module (UDP)
- Python AES-GCM decryption (`AESGCM`)
- `nano` to edit the script (`encrypt.py`)

## What I Did

1. Created a UDP socket and sent `hello` to the server at `10.48.140.104` on port 4000. `SOCK_DGRAM` means UDP, so `sendto()` and `recvfrom()` are used instead of `connect()`.

![Python UDP socket code sending hello to the server](../../cyber-security-101/assets/Pasted%20image%2020260823164448.png)

*Figure: The first script. It imports `socket`, creates a UDP socket with `socket.socket(socket.AF_INET, socket.SOCK_DGRAM)`, sends `b"hello"` to `("10.48.140.104", 4000)` with `sendto()`, receives the reply with `recvfrom(4000)`, and prints it.*

```python
import socket

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.sendto(b"hello", ("10.48.140.104", 4000))
data = sock.recvfrom(4000)
print(data)
```

2. Ran the script. The server replied that I had connected to the super secret server, and asked for a packet with the payload `ready` to receive more information.

![Terminal output showing the server welcome message asking for the ready payload](../../cyber-security-101/assets/Pasted%20image%2020260823164506.png)

*Figure: Running `python3 encrypt.py`. The server reply is `(b"You've connected to the super secret server, send a packet with the payload ready to receive more information", ('10.48.140.104', 4000))`.*

3. Sent `ready` to the same address and port, and printed the reply.

![Python code sending the ready payload to the server](../../cyber-security-101/assets/Pasted%20image%2020260823165238.png)

*Figure: The next step in the script — `sock.sendto(b"ready", ("10.48.140.104", 4000))`, then `readydata = sock.recvfrom(4000)` and `print(readydata)`.*

4. Read the server's reply. It gave the key, the IV, and a SHA256 checksum. It said to decrypt and find the flag that has that checksum, and to send `final` in the next payload to receive all the encrypted flags.

![Server reply giving the key, IV, and SHA256 checksum](../../cyber-security-101/assets/Pasted%20image%2020260823165254.png)

*Figure: The reply to `ready`. It reads `key:thisisaverysecretkey1337 iv:secureiv1337`, followed by "to decrypt and find the flag that has a SHA256 checksum of" and a checksum shown as raw bytes, then "send final in the next payload to receive all the encrypted flags". The reply came from `('10.48.140.104', 4000)`.*

5. Sent `final` and printed the reply.

![Python code sending the final payload to the server](../../cyber-security-101/assets/Pasted%20image%2020260823165553.png)

*Figure: Sending `sock.sendto(b"final", ("10.48.140.104", 4000))`, then receiving and printing the reply with `recvfrom(4000)`.*

6. The first reply after `final` was a single encrypted packet, shown as raw bytes. One receive was not enough, so the script needed a loop to collect every packet.

![First encrypted packet received after sending final](../../cyber-security-101/assets/Pasted%20image%2020260823165612.png)

*Figure: The first encrypted reply after `final` — raw bytes starting `b'h|t:\xe9\xb8\x80\xcc\xaf\x1f5)\xc9\x1d'` from `('10.48.140.104', 4000)`. The terminal then returns to editing `encrypt.py` with `nano`.*

7. Changed the script to keep receiving in a `while True` loop and print each packet with `repr()`, so the raw bytes are visible.

![Python loop receiving and printing every encrypted packet](../../cyber-security-101/assets/Pasted%20image%2020260823171254.png)

*Figure: The updated code. After `sock.sendto(b"final", ("10.48.140.104", 4000))`, a `while True` loop runs `readydata, addrs = sock.recvfrom(4000)` and `print(repr(readydata))` to print every packet.*

8. Collected the encrypted flags. Many packets arrived, most of them starting with the same byte pattern.

![Many encrypted flag packets printed as raw bytes](../../cyber-security-101/assets/Pasted%20image%2020260823171317.png)

*Figure: The encrypted flags received after `final`. Each line is one packet of raw bytes. Most start with `b'h|t:\xe9'`, while a few start differently, for example `b'\xde\xa2\xac9K\xbf\xf0eN'` and `b'\x00\x9dt\x1f\x90\x87P'`. They are not readable as plain text because they are encrypted.*

9. Worked out the AES-GCM decrypt call: the IV, the ciphertext with its tag, and the additional authenticated data (AAD).

![AES-GCM decrypt call with iv, ciphertext_and_tag, and aad arguments](../../cyber-security-101/assets/Pasted%20image%2020260823171419.png)

*Figure: The decrypt call shape — `plaintext = aesgcm.decrypt(iv, ciphertext_and_tag, aad)`. AES-GCM needs the IV (nonce), the ciphertext joined with its authentication tag, and the AAD.*

10. Printed the packets with numbers, lengths, and hex values so each packet could be handled separately. This showed that packets come in pairs: a longer ciphertext packet, then a 16-byte tag packet.

![Packet listing showing packet 26 as 28-byte ciphertext and packet 27 as a 16-byte tag](../../cyber-security-101/assets/Pasted%20image%2020260823175806.png)

*Figure: The numbered packet listing. `PACKET 26` has length 28 and hex `68093ae9949bd2ee6c1236fb34d93aeaca3d8e893b34252b176f80cf`. `PACKET 27` has length 16 and hex `de5adfcdd71894e526692d5962cb8072`. `PACKET 28` follows. The 16-byte packet is the AES-GCM authentication tag for the packet before it.*

11. Put the pieces together for one flag: created the `AESGCM` object with the key, converted the ciphertext and tag from hex, joined them, decrypted with the IV and no AAD (`None`), and printed the plaintext.

![Python AES-GCM decryption code joining ciphertext and tag](../../cyber-security-101/assets/Pasted%20image%2020260823175849.png)

*Figure: The decryption code. `aesgcm = AESGCM(key)`, `ciphertext = bytes.fromhex("68093ae9949bd2ee6c1236fb34d93aeaca3d8e893b34252b176f80cf")`, `tag = bytes.fromhex("de5adfcdd71894e526692d5962cb8072")`, `encrypted = ciphertext + tag`, then `plaintext = aesgcm.decrypt(iv, encrypted, None)` and `print(plaintext)`.*

```python
aesgcm = AESGCM(key)

ciphertext = bytes.fromhex(
    "68093ae9949bd2ee6c1236fb34d93aeaca3d8e893b34252b176f80cf"
)

tag = bytes.fromhex(
    "de5adfcdd71894e526692d5962cb8072"
)

encrypted = ciphertext + tag

plaintext = aesgcm.decrypt(
    iv,
    encrypted,
    None
)

print(plaintext)
```

## Findings

- The server uses a simple step-by-step protocol over UDP: send `hello`, then `ready`, then `final`. Each reply tells you the next payload to send.
- The `ready` reply gave everything needed for decryption: key `thisisaverysecretkey1337`, IV `secureiv1337`, and a SHA256 checksum to identify the correct flag.
- After `final`, the server sent many encrypted packets, not just one. A receive loop was needed to collect them all.
- The packets come in pairs. A ciphertext packet (for example packet 26, 28 bytes) is followed by a 16-byte authentication tag packet (packet 27). AES-GCM decryption needs the ciphertext and tag joined together.
- Most ciphertext packets start with the same bytes (`h|t:` followed by `\xe9`), which fits flags with a common format encrypted with the same key and IV.
- The screenshots end at the decryption code for one flag. The decrypted plaintext, the matching flag, and its checksum check are not shown in the notes, so they are not recorded here.

## Skills Demonstrated

- Writing a UDP client with `SOCK_DGRAM`, `sendto()`, and `recvfrom()`.
- Following a server's instructions through several protocol steps.
- Receiving an unknown number of packets in a loop and printing raw bytes with `repr()`.
- Listing packets with length and hex values to understand their structure.
- Splitting AES-GCM ciphertext and tag, then decrypting with a key and IV.

## What I Learned

- UDP has no connection, so each packet is sent to an address and port with `sendto()`, and replies include the sender's address.
- A server may send many packets after one request. One `recvfrom()` call only gets the first packet.
- AES-GCM decryption needs three things together: the key, the IV, and the ciphertext joined with its 16-byte tag.
- Printing packets as numbered hex makes raw encrypted data much easier to work with.

## Conclusion

I talked to the server over UDP through the `hello`, `ready`, and `final` steps, received the key, IV, checksum, and a set of encrypted flags, and worked out how to decrypt them with AES-GCM by joining each ciphertext packet with its tag packet. The final decrypted flag is not shown in the screenshots.
