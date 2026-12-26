# SMTP (Simple Mail Transfer Protocol)

## Objective

To send an email manually over SMTP using Telnet, and to confirm the same session in Wireshark.

## Tools Used

- Telnet client
- Wireshark (Follow TCP Stream)

## What I Did

1. Connected with Telnet to the mail server. It replied with a `220` greeting from ESMTP Exim.
2. Started the session with `HELO client.thm`. The server replied `250`.
3. Set the sender with `MAIL FROM: <user@client.thm>`. The server replied `250 OK`.
4. Set the recipient with `RCPT TO: <strategos@server.thm>`. The server replied `250 Accepted`.
5. Sent `DATA`. The server replied `354 Enter message, ending with "." on a line by itself`.
6. Typed the `From:`, `To:`, and `Subject: Telnet email` headers, then the message body, then a single `.` on its own line.
7. The server accepted the message with `250 OK` and a message ID. I then typed `quit`.

![Telnet session sending an email over SMTP](../../assets/Pasted%20image%2020260803220740.png)

*Figure: Telnet SMTP session showing `HELO`, `MAIL FROM`, `RCPT TO`, `DATA`, and the accepted message.*

8. Followed the TCP stream in Wireshark to verify the full conversation.

![Wireshark Follow TCP Stream showing the SMTP session](../../assets/Pasted%20image%2020260803220758.png)

*Figure: Wireshark Follow TCP Stream (stream 3) showing the complete SMTP conversation with example.thm.*

## Findings

- Sending email needs its own protocol: the Simple Mail Transfer Protocol.
- SMTP commands used in this session:
  - `HELO` or `EHLO` initiates an SMTP session.
  - `MAIL FROM` specifies the sender's email address.
  - `RCPT TO` specifies the recipient's email address.
  - `DATA` indicates that the client will begin sending the content of the email message.
  - `.` on a line by itself indicates the end of the email message.
- In the Wireshark stream, the server greeting was `220 example.thm ESMTP Exim 4.95 Ubuntu`, and the session ended with `QUIT` and `221 example.thm closing connection`.

## What I Learned

- An email can be sent by hand with a few text commands. No mail client is required.
- The whole SMTP conversation, including the message body, is readable in the capture.

## Conclusion

I sent an email to `strategos@server.thm` over SMTP with Telnet. Wireshark confirmed every command and reply.
