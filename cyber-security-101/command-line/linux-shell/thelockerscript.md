# The Locker Script

## Objective

Secure a locker with a script that verifies the user before opening it. When executed, the script asks for the user's name, company name, and PIN. Access is allowed only if the details match:

- Username: John
- Company name: Tryhackme
- PIN: 7385

Otherwise, access is denied.

## Tools Used

- Bash shell scripting
- nano editor
- `chmod +x` to make the script executable

## What I Did

1. I created the script `locker_script.sh` in nano, starting with the `#!/bin/bash` shebang.
2. I declared three empty variables: `username`, `companyname`, and `pin`.
3. I used a `for` loop over `{1..3}` to ask the three questions one by one. On the first pass it asks for the username, on the second for the company name, and on the third for the PIN. Each answer is stored with `read`.
4. I added a condition that checks all three values together with `&&`. If they match, it prints `authentication successful`. Otherwise, it prints `failed`.
5. I made the script executable with `chmod +x locker_script.sh` and ran it with `./locker_script.sh`.

The loop that collects the three answers:

![Locker script loop asking for username, company name, and PIN](../../assets/Pasted%20image%2020260802184522.png)

*Figure: A `for` loop asks for the username, company name, and PIN, storing each answer in a variable.*

The condition that checks the answers:

![Locker script condition checking username and company name](../../assets/Pasted%20image%2020260802184538.png)

*Figure: The `if` condition checks `$username` and `$companyname` (and the PIN) with `&&` before allowing access.*

## Findings

With the correct details (John, Tryhackme, 7385), the script printed `authentication successful`. With wrong details (alex, la, 093), it printed `failed`.

![Locker script accepting correct details and rejecting wrong details](../../assets/Pasted%20image%2020260802184458.png)

*Figure: Correct details give `authentication successful`; wrong details give `failed`.*

## What I Learned

- Variables and `read` collect user input in a script.
- A `for` loop with `if`/`elif`/`else` can ask different questions on each pass.
- The `&&` operator checks that all conditions are true at the same time.

## Conclusion

The locker script verifies the username, company name, and PIN before allowing access. It combines variables, a loop, and a condition into one working authentication check.
