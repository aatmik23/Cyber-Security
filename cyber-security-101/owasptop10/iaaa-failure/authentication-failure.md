# Authentication Failures

## Overview

Authentication failures are weaknesses in how an application checks who a user is. They let attackers guess, steal, or bypass login credentials and sessions.

## Key Concepts

Common authentication failures include:

- **Username enumeration:** the application reveals whether a username exists. This helps an attacker build a list of valid accounts.
- **Weak or guessable passwords:** passwords are easy to guess, and there is no account lockout or rate limiting to slow down brute-force attacks.
- **Logic flaws in the login or registration flow:** mistakes in the flow let an attacker skip a step or abuse how accounts are created and recovered.
- **Insecure session or cookie handling:** sessions and cookies are not protected properly, so an attacker can steal or reuse them.

Related topics in this area include brute force, session handling, cookies, JWT, OAuth, and MFA.

## Key Takeaways

- Authentication must not reveal which usernames are valid.
- Weak passwords, missing lockout, and missing rate limits make brute force practical.
- Login and registration logic must be checked carefully for bypasses.
- Sessions and cookies need secure handling, because a stolen session can be as useful as a stolen password.
