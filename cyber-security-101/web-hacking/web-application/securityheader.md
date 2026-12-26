# HTTP Security Headers

## Overview

Security headers are response headers that tell the browser how to behave safely. This note covers four of them: Content-Security-Policy, HSTS, X-Content-Type-Options and Referrer-Policy.

## Key Concepts

### 1. Content-Security-Policy (CSP)

Think of CSP as a **guest list for the website**:

```text
Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.tryhackme.com
```

It means: "Only load content from places I trust."

- `default-src 'self'` sets the default rule. `'self'` means the same website or domain. On `https://example.com`, `'self'` means `https://example.com`.
- `script-src` controls where JavaScript can be loaded from. In the example, JavaScript is allowed from `example.com` and `cdn.tryhackme.com`, but not from `evil.com`.

**Why this helps against XSS:** If an attacker injects `<script src="https://evil.com/malware.js"></script>`, the browser checks the policy. Because `evil.com` is not on the allowed list, the script is blocked. CSP can therefore reduce the impact of XSS.

### 2. HSTS

**HSTS** stands for **HTTP Strict Transport Security**. It tells the browser: "Always use HTTPS. Do not use HTTP."

```text
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
```

- `max-age` is how long, in seconds, the browser remembers the HTTPS-only rule. `63072000` seconds is about 2 years.
- `includeSubDomains` also applies the rule to subdomains such as `www.example.com`, `login.example.com` and `api.example.com`.
- `preload` allows the domain to be included in browser-maintained HSTS preload lists. The browser then knows before the first visit that the site should use HTTPS.

**Why this is useful:** In a downgrade or SSL-stripping attack, the attacker tries to keep the connection on HTTP. HSTS makes the browser refuse HTTP for that site while the policy applies.

### 3. X-Content-Type-Options

```text
X-Content-Type-Options: nosniff
```

This means: "Browser, do not guess what type of file this is. Trust the Content-Type I gave you."

For example, if the server sends `Content-Type: text/plain`, it is saying the content is plain text. Without `nosniff`, browsers historically had mechanisms that could try to guess, or sniff, the real content type. With `nosniff`, the browser follows the declared type.

**Memory trick:** `nosniff` means "do not guess".

### 4. Referrer-Policy

Referrer-Policy controls what information the browser tells another website about where the user came from. When a user on `https://example.com/private/account` clicks a link to `https://google.com`, the browser may send the previous page in the `Referer` header. This policy controls how much is shared.

- `no-referrer`: Send nothing. The other website is not told where the user came from.

```text
Referrer-Policy: no-referrer
```

- `same-origin`: Send referrer information only within the same origin. `example.com` to `example.com` is allowed. `example.com` to `evil.com` is not.
- `strict-origin`: Send only the origin, not the full URL, when the protocol remains secure. The destination receives `https://example.com/` instead of `https://example.com/private/account`. The path stays hidden.
- `strict-origin-when-cross-origin`: A balanced, commonly used option. For a same-origin request, the full referrer URL can be sent. For a cross-origin request, only the origin is sent, so the private path is hidden.

## Practical Steps / Commands

| Header | Think of it as | Main purpose |
| --- | --- | --- |
| CSP | Guest list | Controls where resources and scripts can come from |
| HSTS | HTTPS-only rule | Forces HTTPS |
| X-Content-Type-Options | Do not guess | Prevents MIME-type sniffing |
| Referrer-Policy | Privacy setting | Controls what referrer information is shared |

From an attacker's perspective:

```text
CSP                  -> makes injected or external scripts harder to execute
HSTS                 -> makes HTTP downgrade attacks harder
nosniff              -> makes content-type confusion harder
Referrer-Policy      -> limits information that may leak through Referer
```

## Key Takeaways

- CSP controls where content may load from and reduces XSS impact.
- HSTS forces HTTPS and blocks downgrade attacks.
- `nosniff` stops the browser guessing content types.
- Referrer-Policy limits how much URL information leaks to other sites.
- Security headers are defence in depth. They do not make a vulnerable application secure by themselves. For example, CSP can reduce the impact of XSS, but the XSS vulnerability should still be fixed.
