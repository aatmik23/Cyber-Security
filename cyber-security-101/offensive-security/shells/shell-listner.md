# Shell Listeners

## Overview

A listener waits for a reverse shell connection. This note covers three listener tools: Rlwrap with Netcat, Ncat, and Socat.

## Key Concepts

### Rlwrap

Rlwrap is a small utility. It uses the GNU readline library to provide editing, keyboard support, and history.

**Usage example (enhancing a Netcat shell with Rlwrap):**

```bash
attacker@kali:~$ rlwrap nc -lvnp 443
listening on [any] 443 ...
```

This wraps `nc` with `rlwrap`. It allows the use of features like arrow keys and history for better interaction.

### Ncat

Ncat is an improved version of Netcat, distributed by the Nmap project. It provides extra features, like encryption (SSL).

**Usage example (listening for reverse shells):**

```bash
attacker@kali:~$ ncat -lvnp 4444
Ncat: Version 7.94SVN ( https://nmap.org/ncat )
Ncat: Listening on [::]:443
Ncat: Listening on 0.0.0.0:443
```

**Usage example (listening for reverse shells with SSL):**

```bash
attacker@kali:~$ ncat --ssl -lvnp 4444
Ncat: Version 7.94SVN ( https://nmap.org/ncat )
Ncat: Generating a temporary 2048-bit RSA key. Use --ssl-key and --ssl-cert to use a permanent one.
Ncat: SHA-1 fingerprint: B7AC F999 7FB0 9FF9 14F5 5F12 6A17 B0DC B094 AB7F
Ncat: Listening on [::]:443
Ncat: Listening on 0.0.0.0:443
```

The `--ssl` option enables SSL encryption for the listener.

### Socat

Socat is a utility that allows you to create a socket connection between two data sources. In this case, the two sources are two different hosts.

**Default usage example (listening for a reverse shell):**

```bash
attacker@kali:~$ socat -d -d TCP-LISTEN:443 STDOUT
2024/09/23 15:44:38 socat[41135] N listening on AF=2 0.0.0.0:443
```

The `-d` option enables verbose output. Using it again (`-d -d`) increases the verbosity. The `TCP-LISTEN:443` option creates a listener on port `443`. It establishes a server socket for incoming connections. The `STDOUT` option directs any incoming data to the terminal.

## Key Takeaways

- Rlwrap improves a Netcat shell with arrow keys and history.
- Ncat adds features such as SSL encryption.
- Socat connects two data sources and can listen with `TCP-LISTEN`.
