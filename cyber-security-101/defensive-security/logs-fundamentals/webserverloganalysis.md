# Web Server Log Analysis

## Objective

To read an Apache web server access log, understand its fields, and search it with command-line tools.

## Tools Used

- `cat`, `grep`, and `less` on the command line.
- Apache access log at `/var/log/apache2/access.log`.

## What I Did

1. I studied the log file. It contains all the requests made to the website, along with the timeframe, the IP that requested, the request type, and the URL.
2. I studied the fields from a sample Apache access log entry:
   - **Address:** `172.16.0.1` — the IP address of the user who made the request.
   - **Timestamp:** `[06/Jun/2024:13:58:44]` — the time when the request was made to the website.
   - **Request:** The request details.
     - **HTTP Method:** `GET` — tells the website what action to be performed on the request.
     - **URL:** `/` — the requested resource.
   - **Status Code:** `200` — the response from the server. Different numbers indicate different response results.
   - **User-Agent:** `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36` — information about the user's operating system, browser, etc. when making the request.
3. I noted that most systems rotate the logs regularly. This rotation helps them create individual log files for specific timeframes. They do not carry them all in a single log file. Sometimes, two log files may need to be combined. The `cat` command-line utility can be helpful in this case.

```shell-session
root@kali$ cat access1.log access2.log > combined_access.log
```

4. I used `grep` to search the log for one IP address.

```shell-session
root@kali$ grep "192.168.1.1" access.log
192.168.1.1 - - [06/Jun/2024:13:56:44] "GET /about HTTP/1.1" 500 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
192.168.1.1 - - [06/Jun/2024:13:53:44] "GET /products HTTP/1.1" 404 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
192.168.1.1 - - [06/Jun/2024:13:46:44] "GET /about HTTP/1.1" 200 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
```

5. I used `less` to view the log. The `less` command is helpful for handling multiple log files. You may need to analyze specific chunks one by one. The `less` utility helps you view one page at a time.

```shell-session
less access.log
172.16.0.1 - - [06/Jun/2024:13:52:44] "GET /products HTTP/1.1" 404 "-" "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
10.0.0.1 - - [06/Jun/2024:13:48:44] "GET /about HTTP/1.1" 404 "-" "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
```

6. I noted the `less` keys. Press the `spacebar` to move to the next page and `b` to move to the previous page. To search for something in the logs, type `/` followed by the pattern you are searching for and hit enter. Press `n` to navigate to the next occurrence of your search and `N` to navigate to the previous occurrence.
7. I searched the log for `/contact` requests.

![Searching the access log for /contact](../../assets/Pasted%20image%2020260810005406.png)

*Figure: grep "/contact" access.log shows a POST /contact request with status 500 from 172.16.0.1 and a GET /contact request with status 500 from 10.0.0.1, both on 06/Jun/2024.*

## Findings

- Each log line shows the IP address, timestamp, request, status code, and user-agent.
- The search for `192.168.1.1` returned three requests: `GET /about` with status 500, `GET /products` with status 404, and `GET /about` with status 200.
- The search for `/contact` returned a `POST /contact` request with status 500 from 172.16.0.1, and a `GET /contact` request with status 500 from 10.0.0.1.

## What I Learned

- Log rotation creates individual log files for specific timeframes.
- `cat` can combine two log files into one.
- `grep` searches a log for an IP address or a URL pattern.
- `less` views a log one page at a time, with search using `/`, `n`, and `N`.

## Conclusion

Web server access logs record every request with its IP, time, URL, status code, and user-agent. Simple tools like `cat`, `grep`, and `less` are enough to combine, search, and read these logs.
