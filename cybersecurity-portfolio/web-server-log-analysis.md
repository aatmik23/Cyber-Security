# Web Server Log Analysis

**Author:** Aatmik Mishra
**Lab:** TryHackMe — web server log analysis

| Item | Detail |
|---|---|
| Lab | TryHackMe — Web Server Log Analysis (Apache access log) |
| Tools | Linux terminal: `cat`, `grep`, `less` |
| Skills demonstrated | Log field parsing, filtering by IP address and URL path, status code interpretation, log rotation handling |
| Result | Read and searched `access.log`. Found two `500` errors on `/contact` and `404` errors on `/products` and `/about`. |

## Objective

To learn how to read an Apache web server access log. The goal was to understand each field in a log line and to search the logs with basic Linux commands.

## Tools Used

- Apache web server access log (`/var/log/apache2/access.log`)
- Linux terminal
- `cat` — to combine log files
- `grep` — to search the logs
- `less` — to view the logs page by page

## What I Did

1. **I studied the fields in an access log line.** The log file contains all the requests made to the website. It also contains the timeframe, the IP that made the request, the request type, and the URL. The sample fields below are from an Apache web server access log file, found at `/var/log/apache2/access.log`.

   - **Address:** `172.16.0.1` — the IP address of the user who made the request.
   - **Timestamp:** `[06/Jun/2024:13:58:44]` — the time when the request was made to the website.
   - **Request:** the request details.
     - **HTTP Method:** `GET` — tells the website what action to perform on the request.
     - **URL:** `/` — the requested resource.
   - **Status Code:** `200` — the response from the server. Different numbers indicate different response results.
   - **User-Agent:** `Mozilla/5.0 (Macintosh; Intel Mac X 10_12_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36` — information about the user's operating system, browser, etc., when making the request.

2. **I learned about log rotation and combining logs.** Most systems rotate the logs regularly. This rotation helps them create individual log files for specific timeframes. They do not carry all logs in a single log file. But sometimes, we may need to combine two log files. The `cat` command-line utility can be helpful in this case.

   ```shell-session
   root@kali$ cat access1.log access2.log > combined_access.log
   ```

3. **I searched the log by IP address with `grep`.** This shows only the requests made by that one IP address.

   ```shell-session
   root@kali$ grep "192.168.1.1" access.log
   192.168.1.1 - - [06/Jun/2024:13:56:44] "GET /about HTTP/1.1" 500 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
   192.168.1.1 - - [06/Jun/2024:13:53:44] "GET /products HTTP/1.1" 404 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
   192.168.1.1 - - [06/Jun/2024:13:46:44] "GET /about HTTP/1.1" 200 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
   ```

4. **I searched the log for a page path with `grep`.** I searched for `/contact` in `access.log`. The results showed a `POST /contact` request with status code 500 from 172.16.0.1, and a `GET /contact` request with status code 500 from 10.0.0.1.

![](../cyber-security-101/assets/Pasted%20image%2020260810005406.png)

*Figure: Searching access.log for "/contact" with grep — both matching requests returned status code 500.*

5. **I viewed the log page by page with `less`.** The `less` command is helpful for handling multiple log files. You may need to analyse specific chunks one by one. The `less` command-line utility helps you view one page at a time.

   ```shell-session
   less access.log
   172.16.0.1 - - [06/Jun/2024:13:52:44] "GET /products HTTP/1.1" 404 "-" "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
   10.0.0.1 - - [06/Jun/2024:13:48:44] "GET /about HTTP/1.1" 404 "-" "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
   192.168.1.1 -
   ```

   - Press `spacebar` to move to the next page and `b` to move to the previous page.
   - To search for something in the logs, type `/` followed by the pattern you are searching for and press Enter.
   - Press `n` to go to the next occurrence of your search. Press `N` to go to the previous occurrence.

## Findings

| Search | Evidence | Meaning |
|---|---|---|
| `grep "192.168.1.1" access.log` | `GET /about` 500 at 13:56:44, `GET /products` 404 at 13:53:44, `GET /about` 200 at 13:46:44 on 06/Jun/2024 | One client saw a server error, a missing page, and one successful request |
| `grep "/contact" access.log` | `POST /contact` 500 from 172.16.0.1 at 13:55:44, `GET /contact` 500 from 10.0.0.1 at 13:54:44 on 06/Jun/2024 | The `/contact` page failed for two different clients, one minute apart. This points to a server-side problem, not one bad request |
| `less access.log` | `GET /products` 404 from 172.16.0.1 at 13:52:44, `GET /about` 404 from 10.0.0.1 at 13:48:44 | Two different pages returned "not found" to two different clients |

- Each log line shows who made the request, when they made it, what they requested, the server response, and the browser and operating system used. Example: `172.16.0.1`, `[06/Jun/2024:13:58:44]`, `GET /`, status `200`, Chrome 58 on Mac OS X 10_12_3.
- Status codes seen in this log: `200` (success), `404` (page not found), and `500` (server error).
- Log rotation splits logs into individual files for specific timeframes. The `cat` command can combine two log files into one when needed.

**Verdict:** The clearest signal is `/contact`. Two clients, two methods (POST and GET), same `500` error, one minute apart. That pattern is worth reporting to the server owner first.

## Skills Demonstrated

- **Log parsing:** Broke one Apache access log line into IP address, timestamp, method, URL, status code, and user-agent.
- **Filtering:** Used `grep` to isolate all requests from one IP address, and all requests to one page path.
- **Triage:** Compared status codes across clients and times to separate a server problem (`/contact` 500s) from missing pages (404s).
- **Log handling:** Combined rotated logs with `cat` and paged through large logs with `less`, including in-file search with `/`, `n`, and `N`.

## What I Learned

- An Apache access log records every request to the website in one line per request.
- The main fields are the IP address, timestamp, HTTP method, URL, status code, and user-agent.
- The status code shows the server response. Different numbers mean different results, such as 200, 404, and 500 in these logs.
- `grep` is useful to filter logs by IP address or by page path.
- `less` is useful to read a large log page by page and to search inside it with `/`, `n`, and `N`.
- `cat` can combine rotated log files into a single file for analysis.

## Conclusion

I analysed an Apache access log and learned to read each field in a log line. I used `grep` to filter requests by IP address and by page path, `less` to view and search the log page by page, and `cat` to combine log files. These basic commands make it possible to find specific requests quickly in a large log file.
