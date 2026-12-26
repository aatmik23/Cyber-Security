# IMAP (Internet Message Access Protocol)

## Objective

To access and manage email directly on the mail server, select the inbox, and fetch one message. I also noted how IMAP differs from POP3.

## Tools Used

- Telnet-style IMAP session
- Wireshark (Follow TCP Stream)

## What I Did

1. Logged in with `LOGIN`. The server is a Dovecot (Ubuntu) IMAP server, and the login succeeded.
2. Selected the inbox with `SELECT inbox`. The server reported 4 messages exist and 0 are recent. The first unseen message is message 2.
3. Fetched message 3 with `FETCH 3 body[]` to get its header and body.
4. Logged out with `LOGOUT`.

![Wireshark Follow TCP Stream showing the IMAP session](../../assets/Pasted%20image%2020260803223149.png)

*Figure: Wireshark Follow TCP Stream (stream 9) showing IMAP login, `SELECT inbox`, `FETCH 3 body[]`, and `LOGOUT`.*

## Findings

- The fetched message was from `user@client.thm` to `strategos@server.thm`, with the subject "Telnet email".
- Its body said: "Hello. I am using telnet to send you an email!"
- IMAP is an email protocol used to **access and manage emails directly on the mail server**.
- **Default port:** `143` (unencrypted). **Secure version (IMAPS):** `993` (SSL/TLS).
- Emails stay on the **mail server**, so every device sees the same mailbox:

```text
           Phone
             │
             │
Laptop ─── Mail Server ─── Tablet
             │
             │
         Webmail
```

- Reading, deleting, or moving an email on one device is synchronised to the others. This is convenient when you check email from multiple clients.
- POP3 is enough when working from one device. It tends to minimise server storage, because email is downloaded and deleted from the remote server.
- IMAP commands noted in this topic:
  - `LOGIN <username> <password>` authenticates the user.
  - `SELECT <mailbox>` selects the mailbox folder to work with.
  - `FETCH <mail_number> <data_item_name>` fetches a message. Example: `fetch 3 body[]` fetches message number 3, header and body.
  - `MOVE <sequence_set> <mailbox>` moves the specified messages to another mailbox.
  - `COPY <sequence_set> <data_item_name>` copies the specified messages to another mailbox.
  - `LOGOUT` logs out.
- The default ports for the core protocols are:

![Table of protocols, transport protocols, and default ports](../../assets/Pasted%20image%2020260803223252.png)

*Figure: Default ports — TELNET 23, DNS 53, HTTP 80, HTTPS 443, FTP 21, SMTP 25, POP3 110, and IMAP 143.*

## What I Learned

- IMAP keeps mail on the server, so all devices stay in sync.
- The Wireshark stream shows the full message, including headers and body, in plain text.

## Conclusion

I logged in over IMAP, selected the inbox, fetched message 3, and logged out. IMAP suits users who check the same mailbox from several devices.
