# Gobuster Use Case: Directory Enumeration

## Objective

Use Gobuster `dir` mode to enumerate website directories and files. Read the status codes to see which paths can be requested.

## Tools Used

- Gobuster v3.6
- Wordlist: `/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt`
- curl
- Web browser

## What I Did

The `dir` mode allows users to enumerate website directories and their files. Gobuster is powerful because it scans the website and returns the status codes. These status codes immediately tell you if you, as an outside user, can request that directory or not.

1. I scanned `www.offensivetools.thm`:

```bash
gobuster dir -u "www.offensivetools.thm" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

Gobuster used the GET method with 10 threads. The negative status code was 404.

![Gobuster directory scan starting](../../assets/Pasted%20image%2020260820193613.png)

*Figure: Gobuster dir scan of www.offensivetools.thm with the directory-list-2.3-medium wordlist.*

2. I read the results. I found `/cache`, `/tmp`, `/layouts`, `/secret`, and `/administrator` with status 301. I found `/libraries` with status 403.

![Directory scan results](../../assets/Pasted%20image%2020260820193628.png)

*Figure: Results showing /cache, /libraries, /tmp, /layouts, /secret, and /administrator with their status codes.*

3. I scanned inside `/secret` and searched for `.js` files. I used 20 threads:

```bash
gobuster dir -u "www.offensivetools.thm/secret" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x .js -t 20
```

![Scanning the secret directory for JavaScript files](../../assets/Pasted%20image%2020260820193830.png)

*Figure: Gobuster scan of /secret with the .js extension and 20 threads.*

4. I found `/content` and `/uploads` with status 301. I also found `/flag.js` with status 200 and size 22.

![Flag file found in secret directory](../../assets/Pasted%20image%2020260820193903.png)

*Figure: Results showing /content, /uploads, and /flag.js with status 200.*

5. I fetched the flag file with curl:

```bash
curl www.offensivetools.thm/secret/flag.js
```

![Fetching flag.js with curl](../../assets/Pasted%20image%2020260820194055.png)

*Figure: curl request to www.offensivetools.thm/secret/flag.js.*

6. On another target, I scanned `http://10.48.148.106`:

```bash
gobuster dir -u "http://10.48.148.106" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

![Directory scan of the second target](../../assets/Pasted%20image%2020260823192717.png)

*Figure: Gobuster dir scan of http://10.48.148.106.*

7. The scan finished. It found `/guidelines` with status 301, `/protected` with status 401, and `/server-status` with status 403.

![Second target scan results](../../assets/Pasted%20image%2020260823192747.png)

*Figure: Results showing /guidelines (301), /protected (401), and /server-status (403).*

8. I opened `/guidelines/` in the browser. The page said: "Hey bob, did you update that TomCat server?"

![Guidelines page in the browser](../../assets/Pasted%20image%2020260823192813.png)

*Figure: The /guidelines/ page asking bob about updating the Tomcat server.*

9. I opened `/protected/`. The site asked me to sign in with a username and password.

![Protected page sign-in prompt](../../assets/Pasted%20image%2020260823192839.png)

*Figure: Sign-in prompt for http://10.48.148.106/protected/.*

## Findings

- The first target had a `/secret` directory. Inside it, `/flag.js` returned status 200.
- The second target had `/guidelines`, `/protected`, and `/server-status`.
- The guidelines page mentioned a user named bob and a Tomcat server.
- The `/protected/` path required sign-in, which matches its 401 status.

## What I Learned

- Status codes give quick information: 200 means success, 301 means a redirect, 401 means sign-in is required, and 403 means forbidden.
- Scanning inside a found directory can reveal files, such as `flag.js`.
- The `-x` option adds a file extension to the search. The `-t` option sets the number of threads.

## Conclusion

Directory enumeration found hidden paths on both targets. Following up on `/secret` led to a flag file. Following up on `/guidelines` and `/protected` gave a username hint and a sign-in prompt.
