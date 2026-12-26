# Interacting with the Shell

## Overview

Most Linux distributions use **Bash** (Bourne Again Shell) as their default shell. `ls` is a command. Bash is the program that understands and runs that command.

## Key Concepts

- `pwd` prints the current working directory.
- `cd` changes the directory.
- `ls` lists the contents of a directory.
- `cat` displays the contents of a file.
- `grep` searches for a pattern inside a file.

## Practical Steps / Commands

Show the current directory:

```shell-session
user@tryhackme:~$ pwd
/home/user
```

Change into the Desktop directory:

```shell-session
user@tryhackme:~$ cd Desktop
user@tryhackme:~/Desktop$
```

List the contents of the home directory:

```shell-session
user@tryhackme:~$ ls
Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos
```

Display a file with `cat`:

```shell-session
user@tryhackme:~$ cat filename.txt
this is a sample file
this is the second line of the file
```

Search for text inside a file with `grep`:

```shell-session
user@tryhackme:~$ grep THM dictionary.txt
The flag is THM
```

## Key Takeaways

- Bash is the default shell on most Linux distributions and runs the commands you type.
- `pwd`, `cd`, and `ls` help you navigate the file system.
- `cat` reads files and `grep` searches inside them.
