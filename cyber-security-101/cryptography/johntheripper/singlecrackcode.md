# Single Crack Mode in John the Ripper

## Objective

Use John's single crack mode to crack a hash. Single crack mode builds password guesses from the username itself, instead of using a wordlist.

## Tools Used

- John the Ripper (`john`) with `--single`
- GNU nano for editing the hash file

## What I Did

### Word Mangling

Single crack mode works by mangling the username into password guesses. Consider the username "Markus". Some possible passwords could be:

- `Markus1`, `Markus2`, `Markus3` (etc.)
- `MArkus`, `MARkus`, `MARKus` (etc.)
- `Markus!`, `Markus$`, `Markus*` (etc.)

### GECOS

The username and related details come from the account information. GECOS stands for General Electric Comprehensive Operating System. For example, look at `/etc/passwd`:

```
aatmik:x:1000:1000:Aatmik Mishra:/home/aatmik:/bin/bash
```

The fields are:

```
username : password : UID : GID : GECOS : home : shell
```

So here, GECOS = `Aatmik Mishra`. This kind of personal information can feed into password guesses.

For single crack mode, the hash file needs the username in front of the hash. For example:

- From: `1efee03cdcb96d90ad48ccc7b8666033`
- To: `mike:1efee03cdcb96d90ad48ccc7b8666033`

1. In the `John-the-Ripper-The-Basics/Task07` folder, I opened `hash07.txt` in nano. The file contained the username and hash together:

   ```
   Joker:7bf6d9bb82bed1302f331fc6b816aada
   ```

   ![](../../assets/Pasted%20image%2020260814205939.png)

   *Figure: Editing `hash07.txt` in nano, with the line `Joker:7bf6d9bb82bed1302f331fc6b816aada`.*

2. I ran John in single crack mode with the raw MD5 format:

   ```
   john --single --format=raw-md5 hash07.txt
   ```

   John loaded 1 password hash (Raw-MD5). It warned that only 18 candidates were buffered for the current salt, but it still cracked the hash. The password was `Jok3r` for the user `Joker`.

   ![](../../assets/Pasted%20image%2020260814210002.png)

   *Figure: `john --single --format=raw-md5 hash07.txt` cracks the hash and finds the password `Jok3r` for user `Joker`.*

## Findings

- The password for user `Joker` was `Jok3r`, a mangled version of the username.
- No wordlist was needed. Single crack mode generated the guess from the username.

## What I Learned

- Single crack mode mangles the username and GECOS information into password guesses.
- The hash file must be in `username:hash` format so John knows what to mangle.
- Passwords based on the username, like `Jok3r` for `Joker`, fall quickly to this mode.

## Conclusion

Adding the username to the hash file and running `john --single --format=raw-md5` cracked the password `Jok3r` without a wordlist.
