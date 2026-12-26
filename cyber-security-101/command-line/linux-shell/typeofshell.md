# Types of Shells

## Overview

Windows has Command Prompt and PowerShell. Linux has different types of shells available.

## Key Concepts

### Checking and Changing Your Shell

To see which shell you are using, run `echo $SHELL`. In the screenshot, the current shell is `/bin/bash`.

![echo $SHELL showing /bin/bash](../../assets/Pasted%20image%2020260802180723.png)

*Figure: `echo $SHELL` shows the current shell is `/bin/bash`.*

To see the available shells, read the `/etc/shells` file with `cat /etc/shells`. It lists valid login shells such as `/bin/sh`, `/bin/bash`, `/bin/rbash`, `/bin/dash`, `/usr/bin/tmux`, `/usr/bin/screen`, and `/bin/zsh`.

![cat /etc/shells listing valid login shells](../../assets/Pasted%20image%2020260802180757.png)

*Figure: `cat /etc/shells` lists the valid login shells on the system.*

To use another shell, type its name:

```shell-session
user@tryhackme:~$ zsh
tryhackme%
```

To change the shell permanently, use `chsh`:

```shell
chsh -s /usr/bin/zsh
```

### Bourne Again Shell (Bash)

Bash combined the different capabilities of sh, ksh, and csh. It has a tab completion feature. Bash keeps a history file and logs all of your commands. Use `history` to view them.

### Friendly Interactive Shell (Fish)

Fish focuses on user-friendliness, with syntax that is feasible for beginner users. It has auto spell correction and a command prompt with themes. Fish also provides scripting, tab completion, and command history. Syntax highlighting is built into this shell.

### Z Shell (Zsh)

Zsh is a modern shell that combines the functionalities of some previous shells. It has advanced tab completion and is capable of writing scripts. It has auto spell correction. It offers extensive customization, which may make it slower than other shells. It also has tab completion, command history, and several other features.

## Practical Steps / Commands

```shell
echo $SHELL          # show the current shell
cat /etc/shells      # list available shells
zsh                  # start using zsh
chsh -s /usr/bin/zsh # change the shell permanently
history              # view command history in Bash
```

## Key Takeaways

- `echo $SHELL` shows your current shell and `cat /etc/shells` lists the available ones.
- `chsh -s` changes the default shell permanently.
- Bash, Fish, and Zsh all offer tab completion and command history, with different levels of customization and user-friendliness.
