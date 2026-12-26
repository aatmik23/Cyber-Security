# Command Prompt

## Overview

The Command Prompt is used to run commands such as `hostname`, `whoami`, `netstat`, and `net`. Adding `/?` after a command shows its help or manual, for example `ipconfig /?`.

## Key Concepts

- `hostname` shows the name of the computer.
- `whoami` shows the current user.
- `cls` clears the Command Prompt screen.
- `netstat` displays protocol statistics and current TCP/IP network connections.
- `net` is used for network and account tasks. Its syntax lists options such as `ACCOUNTS`, `GROUP`, `LOCALGROUP`, `SHARE`, `START`, `STOP`, `USER`, and `VIEW`.
- `net help user` shows the syntax and description of the `NET USER` command.

## Practical Steps / Commands

Run `hostname` to see the computer name. In this lab, the hostname was `THM-WINFUN2`.

![hostname command output showing THM-WINFUN2](../assets/Pasted%20image%2020260731175124.png)

*Figure: The `hostname` command shows the computer name `THM-WINFUN2`.*

Run `whoami` to see the current user. Here it was `thm-winfun2\administrator`.

![whoami command output showing the current user](../assets/Pasted%20image%2020260731175134.png)

*Figure: The `whoami` command shows the current user, `thm-winfun2\administrator`.*

Run `netstat` to see active connections. The screenshot shows one established TCP connection on local port 3389. Running `netstat /?` shows the help text and the full syntax:

```text
NETSTAT [-a] [-b] [-e] [-f] [-n] [-o] [-p proto] [-r] [-s] [-x] [-t] [interval]
```

![netstat output and netstat help syntax](../assets/Pasted%20image%2020260731175250.png)

*Figure: `netstat` shows an established TCP connection, and `netstat /?` shows the command syntax.*

Run `net` on its own to see its syntax and the list of options it accepts.

![net command syntax](../assets/Pasted%20image%2020260731175337.png)

*Figure: The `net` command syntax, listing options such as `USER`, `GROUP`, and `SHARE`.*

Run `net help user` for help on `NET USER`. `NET USER` creates and modifies user accounts on computers. Used without switches, it lists the user accounts for the computer. The user account information is stored in the user accounts database.

![net help user output](../assets/Pasted%20image%2020260731175440.png)

*Figure: `net help user` shows the `NET USER` syntax and description.*

## Key Takeaways

- `hostname` and `whoami` identify the machine and the current user.
- `netstat` shows current TCP/IP network connections.
- Adding `/?` or using `net help <option>` shows help for a command.
- `cls` clears the screen.
