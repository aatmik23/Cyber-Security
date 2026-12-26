# FTP (File Transfer Protocol)

## Objective

To log in to an FTP server, list its files, and download a file. The session also shows the FTP commands behind those actions in Wireshark.

## Tools Used

- FTP client in the terminal
- Wireshark (Follow TCP Stream)

## What I Did

1. Connected to the FTP server. The server listens on TCP port 21 by default and replied `220 (vsFTPd 3.0.5)`.
2. Logged in with the username `anonymous`. The server asked for a password with `331 Please specify the password.` and then replied `230 Login successful.`
3. Noted that the remote system type is UNIX and that binary mode was used to transfer files.
4. Ran `ls` to list files. The client sends this as the `LIST` command.

![FTP login as anonymous and the ls command](../../assets/Pasted%20image%2020260803214554.png)

*Figure: FTP login as `anonymous` to a vsFTPd 3.0.5 server, followed by the `ls` command.*

5. Downloaded the file with `get coffee.txt`. This allowed me to retrieve the file I wanted.
6. Followed the TCP stream in Wireshark to see the full conversation.

![Wireshark Follow TCP Stream showing the FTP session](../../assets/Pasted%20image%2020260803214940.png)

*Figure: Wireshark Follow TCP Stream (stream 12) showing `USER`, `PASS`, `LIST`, `TYPE A`, `RETR coffee.txt`, and `QUIT`.*

## Findings

- The stream shows `USER anonymous`, `PASS`, `SYST`, `PASV`, `LIST`, `TYPE A`, and `RETR coffee.txt`.
- The server replied `150 Opening BINARY mode data connection for coffee.txt (1480 bytes).` and then `226 Transfer complete.`
- The session ended with `QUIT` and `221 Goodbye.`
- FTP commands used in this topic:
  - `USER` inputs the username.
  - `PASS` enters the password.
  - `RETR` (retrieve) downloads a file from the FTP server to the client.
  - `STOR` (store) uploads a file from the client to the FTP server.
- FTP has two transfer modes, because text and other files are handled differently:

| Mode | Used for |
| --- | --- |
| ASCII | Text files |
| Binary | Images, videos, PDFs, ZIPs, executables, etc. |

ASCII mode is for **plain text files** such as `.txt`, `.html`, `.css`, `.js`, `.c`, and `.py`.

## What I Learned

- A simple client command such as `ls` or `get coffee.txt` becomes a protocol command such as `LIST` or `RETR` on the wire.
- Following the TCP stream in Wireshark makes the whole FTP conversation readable, including the login.

## Conclusion

I logged in to the FTP server as `anonymous`, listed the directory, and retrieved `coffee.txt`. The Wireshark stream confirmed each command and server reply.
