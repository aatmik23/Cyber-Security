# Broken Access Control

## Overview

Broken access control happens when the server does not properly enforce who can access what on every request.

## Key Concepts

### Insecure Direct Object Reference (IDOR)

IDOR is a common example. Changing an ID in a request, for example `?id=7` to `?id=6`, lets you see or edit someone else's data. When this works, access control is broken.

### Privilege Escalation

Broken access control can lead to privilege escalation:

- **Horizontal privilege escalation:** a user accesses another user's data or actions at the same role level.
- **Vertical privilege escalation:** a user reaches admin-only actions.

Both happen because the application trusts the client too much. The server must check permission on every request instead of trusting the ID or role sent by the client.

## Key Takeaways

- Access control must be enforced on the server, on every request.
- Changing an object ID must never give access to another user's data.
- Horizontal escalation affects users at the same level. Vertical escalation reaches higher-privilege actions.
