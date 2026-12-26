# Automated SQL Injection with SQLMap

## Objective

Use SQLMap to test a URL for SQL injection. Then extract database names, table names, and table records step by step.

## Tools Used

- SQLMap 1.2.4#stable

## What I Did

SQLMap has a `--wizard` flag. When you use this flag, the tool guides you through each step and asks questions to complete the scan. This makes it a perfect option for beginners.

The target URL was `http://sqlmaptesting.thm/search?cat=1`. It uses a parameter `cat` that takes the value `1`. When a site uses GET parameters in URLs to retrieve data, you can test that URL with the `-u` flag in SQLMap.

1. I tested the URL for SQL injection:

```bash
sqlmap -u http://sqlmaptesting.thm/search/cat=1
```

![Testing URL for SQL injection](../../assets/Pasted%20image%2020260822213702.png)

*Figure: SQLMap testing the URL http://sqlmaptesting.thm/search/cat=1 for SQL injection.*

2. SQLMap found that the `cat` parameter (GET) was injectable. It reported boolean-based blind, error-based, AND/OR time-based blind, and UNION query injection types. The back-end DBMS was MySQL.

![Injection types found for the cat parameter](../../assets/Pasted%20image%2020260822213815.png)

*Figure: SQLMap results for parameter cat, showing boolean-based blind, error-based, time-based blind, and UNION query payloads.*

3. I extracted the database names with `--dbs`. The `--dbs` flag helps you extract all the database names:

```bash
sqlmap -u http://sqlmaptesting.thm/search/cat=1 --dbs
```

![Extracting database names](../../assets/Pasted%20image%2020260822214023.png)

*Figure: SQLMap run with --dbs to fetch database names.*

4. SQLMap found two available databases: `users` and `members`.

![Available databases](../../assets/Pasted%20image%2020260822214034.png)

*Figure: SQLMap output showing available databases users and members.*

5. I extracted the tables of the `users` database. To extract information about the tables of a database, use `-D database_name --tables`:

```bash
sqlmap -u http://sqlmaptesting.thm/search/cat=1 -D users --tables
```

![Extracting tables from the users database](../../assets/Pasted%20image%2020260822214051.png)

*Figure: SQLMap run with -D users --tables to fetch table names.*

6. SQLMap found three tables: `johnath`, `alexas`, and `thomas`.

![Tables in the database](../../assets/Pasted%20image%2020260822214106.png)

*Figure: SQLMap output showing three tables: johnath, alexas, and thomas.*

7. I dumped the records of the `thomas` table. To enumerate the records in a table, use `-D database_name -T table_name --dump`:

```bash
sqlmap -u http://sqlmaptesting.thm/search/cat=1 -D users -T thomas --dump
```

![Dumping the thomas table](../../assets/Pasted%20image%2020260822214122.png)

*Figure: SQLMap run with -D users -T thomas --dump to extract records.*

8. SQLMap asked whether to crack the hashes via a dictionary-based attack. I answered `n`. The table had one entry, with the columns Date, name, and pass. The entry was dated 09/09/2024, with name Thomas THM and pass testing.

![Dumped table entry](../../assets/Pasted%20image%2020260822214140.png)

*Figure: Dumped thomas table showing one entry with Date, name, and pass columns.*

### Cookie-Based Testing

SQLMap supports cookie-based testing via the `--cookie` flag. Session values such as `PHPSESSID`, `JSESSIONID`, or authentication tokens can be passed directly in the request. For example:

```bash
--cookie="SESSIONID=abcdef123456"
```

This lets SQLMap accurately test injection points that are only reachable after authentication.

### Testing an Intercepted Request

Intercept a POST request on the login or registration page and save it as a text file. Then give that file to SQLMap:

```bash
user@ubuntu:~$ sqlmap -r intercepted_request.txt
```

## Findings

- The `cat` GET parameter was injectable with several injection types.
- The back-end DBMS was MySQL.
- Two databases were found: `users` and `members`.
- The `users` database contained the tables `johnath`, `alexas`, and `thomas`.
- The `thomas` table contained one entry, including a plain password value.

## What I Learned

- The workflow is step by step: test the URL, list databases with `--dbs`, list tables with `-D` and `--tables`, then dump records with `-T` and `--dump`.
- The `--wizard` flag guides beginners through the scan.
- The `--cookie` flag tests pages that need authentication.
- The `-r` flag tests a saved, intercepted request, such as a POST login request.

## Conclusion

SQLMap automated the full extraction process. From one injectable parameter, it listed the databases, the tables, and the records inside a table.
