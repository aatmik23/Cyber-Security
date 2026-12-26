# POP3 (Post Office Protocol Version 3)

## Objective

To connect to a mail server over POP3, log in, check the mailbox, list the messages, and retrieve one message.

## Tools Used

- Telnet client

## What I Did

1. Connected with Telnet to port 110. The server replied `+OK [XCLIENT] Dovecot (Ubuntu) ready.`
2. Logged in with `USER linda` and `PASS`. The server replied `+OK Logged in.`
3. Ran `STAT` to check the mailbox. The reply was `+OK 4 2216`, so there were 4 messages with a total size of 2216.
4. Ran `list` to list the messages and their sizes: 690, 589, 483, and 454.
5. Started retrieving message 3 with `RETR 3`.

![Telnet session to a POP3 server on port 110](../../assets/Pasted%20image%2020260803222256.png)

*Figure: Telnet session to POP3 port 110 showing login, `STAT`, `list`, and `RETR 3`.*

## Findings

- POP3 is an email protocol used to **download emails from a mail server to your local computer**.
- **Default port:** `110` (unencrypted). **Secure version (POP3S):** `995` (SSL/TLS).
- POP3 commands noted in this topic:
  - `USER <username>` identifies the user.
  - `PASS <password>` provides the user's password.
  - `STAT` requests the number of messages and the total size.
  - `LIST` lists all messages and their sizes.
  - `RETR <message_number>` retrieves the specified message.
  - `DELE <message_number>` marks a message for deletion.
  - `QUIT` ends the POP3 session and applies changes, such as deletions.

## What I Learned

- POP3 commands are simple text commands, and the server answers each one with `+OK`.
- The username and password are visible in the session, so plain POP3 on port 110 is not encrypted.

## Conclusion

I logged in over POP3, confirmed 4 messages totalling 2216 in size, listed them, and began retrieving message 3.
