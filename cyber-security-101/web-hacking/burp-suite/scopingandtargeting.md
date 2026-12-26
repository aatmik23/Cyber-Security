# Scoping and Targeting in Burp Suite

## Objective

Limit Burp Suite to the target application only, so that unrelated traffic does not fill the Proxy history and site map.

## Tools Used

- Burp Suite Target site map
- Burp Suite Proxy settings

## What I Did

1. Opened the Target site map and right-clicked the target host, `http://10.48.158.234/`.
2. Selected **Add to scope** from the context menu. The menu also offered Scan, Expand branch, Collapse branch, Delete host, Copy URLs in this host and Copy links in this host.

![](../../assets/Pasted%20image%2020260819212925.png)
*Figure: The site map context menu with "Add to scope" highlighted for the target host.*

3. Noted that turning off logging for out-of-scope traffic is not enough. The proxy still intercepts everything.
4. Opened the **Proxy settings** sub-tab and, in the "Intercept client requests" section, added the rule `And` `URL` `Is in target scope`.

![](../../assets/Pasted%20image%2020260819213124.png)
*Figure: Proxy interception rules, including the rule that the URL must be in target scope.*

## Findings

- Scope alone controls what is logged and shown. It does not stop interception by itself.
- The interception rule "URL is in target scope" makes the proxy stop only in-scope requests.
- The site map filter was hiding not-found items, CSS, images and other binary content, 4xx responses and empty folders.

## What I Learned

- Add the host to scope first, then restrict interception to in-scope URLs.
- This keeps testing focused on the target and makes the history easier to read.

## Conclusion

Scoping plus an in-scope interception rule gives a clean, target-only workflow in Burp Suite.
