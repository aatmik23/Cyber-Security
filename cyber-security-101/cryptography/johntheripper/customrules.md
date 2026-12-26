# Custom Rules in John the Ripper

## Overview

John the Ripper can change words from a wordlist before trying them. These changes are called rules. Custom rules let you generate password variations, such as adding a number and a symbol to the end of each word.

## Key Concepts

Custom rules are defined in the `john.conf` file, found in `/opt/john/john.conf`.

### Rule Commands

- `Az` — takes the word and appends the characters you define
- `A0` — takes the word and prepends the characters you define
- `c` — capitalises the first letter

### Character Classes

- `[0-9]` — includes numbers 0-9
- `[0]` — includes only the number 0
- `[A-z]` — includes both uppercase and lowercase letters
- `[A-Z]` — includes only uppercase letters
- `[a-z]` — includes only lowercase letters
- `[!£$%@]` — includes the symbols `!`, `£`, `$`, `%`, and `@`

For example, `Az` appends something to the end of the word, and `[0-9]` means that something can be any number from 0 to 9. So from the word `password`, John can generate:

```
password0
password1
password2
...
password9
```

## Practical Steps

### Example: The PoloPassword Rule

This custom rule is defined in `john.conf`:

```
[List.Rules:PoloPassword]
cAz"[0-9] [!£$%@]"
```

It uses the following:

- `c` — capitalises the first letter
- `Az` — appends to the end of the word
- `[0-9]` — a number in the range 0-9
- `[!£$%@]` — one of these symbols after the number

So a word like `password` becomes variations like `Password1!`, `Password2@`, and so on.

To use the rule, pass the `--rule=PoloPassword` flag. The full command is:

```
john --wordlist=[path to wordlist] --rule=PoloPassword [path to file]
```

## Key Takeaways

- Custom rules are defined in `/opt/john/john.conf`.
- `Az` appends, `A0` prepends, and `c` capitalises the first letter.
- Character classes such as `[0-9]` and `[!£$%@]` control what gets added.
- Run a custom rule with `--rule=<name>`, for example `--rule=PoloPassword`.
