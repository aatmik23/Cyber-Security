# Burp Suite Basics — Case Study

## Objective

Learn the basic Burp Suite proxy workflow. Launch Burp Suite Community Edition, route browser traffic through Burp, intercept and modify an HTTP request, populate the Target site map, set a scope, import the PortSwigger CA for HTTPS inspection, and test a simple reflected XSS through intercepted form data.

## Tools Used

- Burp Suite Community Edition (Dashboard, Proxy, Target, Settings)
- A browser configured with FoxyProxy, or Burp's built-in browser
- Firefox, for importing the Burp CA certificate

## What I Did

1. Started Burp Suite Community and opened the main interface with the Dashboard, Proxy and Target tabs.
2. Checked Burp Settings to understand User options versus Project options, including Sessions, Updates, Hotkeys and Client TLS Certificates. Community Edition does not persist project settings between sessions.
3. Configured FoxyProxy to send browser traffic to `127.0.0.1:8080` and confirmed the requests appeared in Burp Proxy.
4. Added the target, `http://MACHINE_IP/`, to the Target scope. In the site map, this is done by right-clicking the host and choosing **Add to scope**.

![](../../assets/Pasted%20image%2020260819215443.png)
*Figure: Right-clicking the target host (10.48.158.234) in the site map and selecting "Add to scope".*

5. Enabled the Proxy interception condition so that only URLs in scope are intercepted. This keeps unrelated traffic out of the Proxy history and site map.
6. Downloaded the Burp CA from `http://burp/cert`, imported it into Firefox, and trusted it for website identification. This lets Burp inspect HTTPS without browser TLS warnings.
7. Browsed the target so the site map filled with endpoints. The site map showed the unusual endpoint named in the lab tasks, along with paths such as `/about/`, `/assets/`, `/contact`, `/privacy`, `/products` and `/ticket`.

![](../../assets/Pasted%20image%2020260819215238.png)
*Figure: The Target site map listing discovered paths, with a GET request to the unusual endpoint returning status 200.*

8. Intercepted the POST request to the support form at `/ticket`. The original request carried the email value `pentester%40example.thm` with the content `test+attack`.
9. Replaced the email field with a URL-encoded XSS payload and forwarded the modified request.

![](../../assets/Pasted%20image%2020260819215348.png)
*Figure: The intercepted /ticket request before modification, with the normal email value in the body.*

![](../../assets/Pasted%20image%2020260819215412.png)
*Figure: The same request after the email field was replaced with a script payload that raises an alert.*

## Findings

- Burp Community opens to a main interface where the Proxy and Target tabs are available after clicking **Start Burp**.
- Some settings are User options and others are Project options. The Type filter in Settings shows which is which.
- Correct FoxyProxy settings (`127.0.0.1:8080`) plus Intercept switched on make browser requests appear in Burp Proxy. A wrong IP or port, or leaving Intercept off, are common mistakes.
- Adding the host to scope and intercepting only in-scope URLs keeps the Proxy history and site map clean and readable.
- Importing the PortSwigger CA and marking it trusted lets Burp intercept HTTPS without browser warnings. Forgetting the trust checkbox causes repeated TLS warnings.
- Browsing the target populated the site map and revealed extra endpoints, which made enumeration straightforward.
- Modifying the intercepted `/ticket` POST request triggered the reflected XSS. This shows how request manipulation in Proxy can confirm weak input handling.

## What I Learned

- The basic workflow is: launch Burp, configure the browser proxy, confirm interception, add the target to scope, import the CA for HTTPS, enumerate with Proxy and the site map, then modify requests to test for vulnerabilities.
- Scope management keeps the Proxy history and site map relevant during testing.
- The browser must trust the Burp CA before HTTPS traffic can be inspected cleanly.
- Intercepting and editing requests, with URL-encoding where needed, is a practical way to test input validation.
- Proxy, Repeater and the site map give a repeatable workflow for manual testing.

## Conclusion

These steps give a solid base for manual web application testing with Burp Suite. The next steps are to practise repeated request changes in Repeater, try payload variations with Intruder where available, and repeat scope and CA setup in more labs.
