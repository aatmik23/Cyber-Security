# Linux Fundamentals Part 1

## Overview

This note covers basic Linux commands, file operations, permissions, common directories, and ways to download and transfer files.

## Key Concepts

### Basic Commands

| Command | Description |
| --- | --- |
| `whoami` | Tells you who you are on the system |
| `echo` | Outputs some specific text that is provided |
| `ls` | Lists what is in the current folder |
| `cd` | Change directory — move into a folder |
| `cat` | Shows the contents of a file |
| `pwd` | Print working directory — "where am I?" |
| `find` | Searches for files by their name. For example, `find -name passwords.txt` |
| `grep` | Searches inside a file for text. For example, `grep "password123" passwords.txt` |
| `&` | Runs the command in the background. It does not wait for the command to finish before you can do anything else. This is helpful for commands that might take a while, or that you want to keep running. |
| `&&` | Runs both commands, but waits for the first command to finish before the next. Like a set of dominoes. |
| `>` | Redirects output to a file. This operator overwrites anything that exists in the file. |
| `>>` | Redirects output to a file, but adds the output to the bottom of the file instead of overwriting it. |

More useful forms:

- `ls -a` shows hidden folders.
- `ls --help` shows help for the `ls` command.
- `man ls` opens the manual for `ls`.

### SSH

SSH gives a remote shell. Connect with a username and IP address, then enter the password:

```bash
ssh username@ip
```

### File Operations

| Command | Meaning | Description |
| --- | --- | --- |
| `touch` | touch | Create a file |
| `mkdir` | make directory | Create a folder |
| `cp` | copy | Copy a file or folder |
| `mv` | move | Move a file or folder |
| `rm` | remove | Remove a file or folder |
| `file` | file | Determine the type of a file |

To remove a directory and its contents:

```bash
rm -R directoryname
```

### Permissions

Use `ls -l` to see file permissions and details:

```text
Permissions  Links   Owner   Group   Size    Date                 Name
-rw-r--r--             1        user2       user2   14      May 5 2021   important
            ↑
         Hard link count
```

The permission string is split into three groups of three:

| Position | Applies To | Permissions |
| --- | --- | --- |
| First 3 | Owner | `rwx` |
| Next 3 | Group | `rwx` |
| Last 3 | Others | `rwx` |

Each permission has a numeric value:

| Permission | Value |
| --- | --- |
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

### Common Directories

- **`/etc`** is the common location to store system files used by the operating system. It contains the `sudoers` file, which gives permission to run `sudo` or a set of commands as the root user. It also contains the `passwd` and `shadow` files. The system stores the passwords for each user in an encrypted format called SHA512.
- **`/var`** stores data that is frequently accessed or written by services or applications running on the system. For example, log files from running services and applications are written in `/var/log`. Other folders noted here are `log`, `opt`, and `tmp`.
- **`/root`** is the home directory for the "root" user.
- **`/tmp`** stores data that is accessed once or twice. Similar to memory, once the computer is restarted, the contents of this folder are cleared out.

## Practical Steps / Commands

### Downloading Files with Wget

```bash
wget https://assets.tryhackme.com/additional/linux-fundamentals/part3/myfile.txt
```

### Transferring Files with SCP (SSH)

| Variable | Value |
| --- | --- |
| The IP address of the remote system | 192.168.1.30 |
| User on the remote system | ubuntu |
| Name of the file on the local system | important.txt |
| Name to store the file as on the remote system | transferred.txt |

Copy a file to the remote system:

```bash
scp important.txt ubuntu@192.168.1.30:/home/ubuntu/transferred.txt
```

Copy a file from the remote system:

```bash
scp ubuntu@192.168.1.30:/home/ubuntu/documents.txt notes.txt
```

### Serving Files over the Web

Start a simple web server from the host:

```bash
python3 -m http.server
```

Then download the file from the other machine with `wget`:

```shell-session
tryhackme@mymachine:~# wget http://10.48.188.206:8000/myfile
```

## Key Takeaways

- `ls`, `cd`, `cat`, and `pwd` are the basic commands for moving around and reading files.
- `&` runs a command in the background. `&&` waits for the first command to finish.
- `>` overwrites a file. `>>` appends to it.
- Permissions are grouped for owner, group, and others, with values 4, 2, and 1 for read, write, and execute.
- Files can be downloaded with `wget`, transferred with `scp`, or served with a Python web server.
