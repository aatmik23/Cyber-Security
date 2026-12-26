# Fake Network to Aid Analysis with INetSim

## Objective

Set up a fake network service with INetSim. Point DNS replies to the analysis machine at `10.49.151.136`. Then check the INetSim connection report.

## Tools Used

- INetSim (Internet Services Simulation Suite)
- GNU nano
- Web browser

## What I Did

1. I opened the INetSim configuration file:

```bash
sudo nano /etc/inetsim/inetsim.conf
```

I looked for the value `#dns_default_ip 0.0.0.0`.

![INetSim configuration file in nano](../../assets/Pasted%20image%2020260813112146.png)

*Figure: The inetsim.conf file in nano, showing the dns_default_ip setting and its default value of 127.0.0.1.*

2. I removed the `#` and set `dns_default_ip` to my IP address, `10.49.151.136`.

3. I confirmed the change:

```bash
cat /etc/inetsim/inetsim.conf | grep dns_default_ip
```

The output showed `dns_default_ip 10.49.151.136`.

![Confirming the dns_default_ip value](../../assets/Pasted%20image%2020260813112541.png)

*Figure: Terminal output confirming dns_default_ip is set to 10.49.151.136.*

4. I started INetSim:

```bash
sudo inetsim
```

INetSim 1.3.2 started. It used the log directory `/var/log/inetsim/`, the data directory `/var/lib/inetsim/`, the report directory `/var/log/inetsim/report/`, and the configuration file `/etc/inetsim/inetsim.conf`. The configuration file was parsed successfully.

![INetSim starting](../../assets/Pasted%20image%2020260813112735.png)

*Figure: INetSim 1.3.2 starting and parsing the configuration file successfully.*

5. I opened `10.49.151.136` in the browser. The page said: "This is the default HTML page for INetSim HTTP server fake mode."

![INetSim fake HTTP page](../../assets/Pasted%20image%2020260813113226.png)

*Figure: Browser showing the default HTML page for INetSim HTTP server fake mode at 10.49.151.136.*

6. I read the connection report. Reports are usually saved in the `/var/log/inetsim/report/` directory.

The notes show this example output:

```text
Report written to '/var/log/inetsim/report/report.2594.txt' (14 lines)
=== INetSim main process stopped (PID 2594) ===
```

To read a report file, use a command like this. The file name may differ on your machine:

```bash
sudo cat /var/log/inetsim/report/report.2594.txt
```

In my run, I read `report.2300.txt`. It showed HTTPS connections to `https://10.49.151.136/`, `https://10.49.151.136/favicon.ico`, and `https://10.49.151.136/second_payload.ps1`.

![INetSim connection report](../../assets/Pasted%20image%2020260813114132.png)

*Figure: INetSim report for session 2300, showing HTTPS GET requests for /, /favicon.ico, and /second_payload.ps1.*

## Findings

- The `dns_default_ip` value was changed from the commented default to `10.49.151.136`.
- INetSim parsed the configuration file successfully and started its fake services.
- The browser received the default INetSim fake HTML page.
- The report recorded the HTTPS requests, including a request for `second_payload.ps1`.

## What I Learned

- INetSim simulates internet services, so a sample can be observed without a real network.
- The `dns_default_ip` setting controls the IP address returned in DNS replies.
- The connection report in `/var/log/inetsim/report/` shows what was requested.

## Conclusion

The fake network worked. DNS replies pointed to the analysis machine, the fake HTTP page was served, and the report recorded the connections.
