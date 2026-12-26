# SQLMap Practice

## Objective

Use SQLMap against a login endpoint found in the browser. Extract the database name, the table name, and then dump the table.

## Tools Used

- SQLMap
- Browser developer tools (Network tab)

## What I Did

1. I tried to log in on `10.48.154.136`. The page showed an "error" alert. In the Network tab, I found a GET request to the login endpoint with `email` and `password` parameters. The status was 200 OK.

![Login error and network request](../../assets/Pasted%20image%2020260822214713.png)

*Figure: Login error alert and the GET request to /ai/includes/user_login with email and password parameters.*

2. I gave that URL to SQLMap with the `-u` flag:

```bash
sqlmap -u 'http://10.48.154.136/ai/includes/user_login?email=hiii&password=assdsd'
```

![SQLMap testing the login URL](../../assets/Pasted%20image%2020260822220104.png)

*Figure: SQLMap starting against the user_login URL with email and password parameters.*

3. I listed the databases with `--dbs`:

```bash
sqlmap -u 'http://10.48.154.136/ai/includes/user_login?email=test&password=test' --dbs
```

![Listing databases with SQLMap](../../assets/Pasted%20image%2020260822221216.png)

*Figure: SQLMap run with --dbs against the login URL.*

4. SQLMap identified the back-end DBMS as MySQL >= 5.0.12 (MariaDB fork). It fetched the database names. It resumed a partial value, `information_sch`, and warned that the time-based comparison required a larger statistical sample.

![Database enumeration output](../../assets/Pasted%20image%2020260822221158.png)

*Figure: SQLMap output showing MySQL (MariaDB fork) and database name fetching in progress.*

5. I listed the tables in the `ai` database:

```bash
sqlmap -u 'http://10.48.154.136/ai/includes/user_login?email=hiii&password=assdsd' -D ai --tables
```

![Listing tables in the ai database](../../assets/Pasted%20image%2020260822221606.png)

*Figure: SQLMap run with -D ai --tables against the login URL.*

6. SQLMap found one table in the `ai` database. The table was named `user`. It also adjusted the time delay to 1 second due to good response times.

![Table found in the ai database](../../assets/Pasted%20image%2020260822221554.png)

*Figure: SQLMap output showing database ai with one table named user.*

7. I dumped the `user` table:

```bash
sqlmap -u 'http://10.48.154.136/ai/includes/user_login?email=hiii&password=assdsd' -D ai -T user --dump
```

![Dumping the user table](../../assets/Pasted%20image%2020260822221712.png)

*Figure: SQLMap run with -D ai -T user --dump against the login URL.*

## Findings

- The login endpoint accepted `email` and `password` as GET parameters.
- The back-end DBMS was MySQL >= 5.0.12 (MariaDB fork).
- The database was named `ai`.
- The `ai` database had one table, named `user`.
- The dump command was run against the `user` table.

## What I Learned

- The browser Network tab helps find the real request behind a login form.
- A login URL with GET parameters can be given directly to SQLMap with `-u`.
- The same step-by-step flow works here: `--dbs`, then `-D ai --tables`, then `-D ai -T user --dump`.

## Conclusion

Starting from a failed login, I found the login request, tested it with SQLMap, and extracted the database and table structure. The final step dumped the `user` table.
