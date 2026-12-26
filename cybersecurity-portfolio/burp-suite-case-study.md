# Burp Suite Case Study: Proxy Setup, Scope, Site Map, and Reflected XSS

**Author:** Aatmik Mishra
**Lab:** TryHackMe — Burp Suite Basics

| Item | Detail |
|---|---|
| Lab | TryHackMe — Burp Suite Basics |
| Tools | Burp Suite Community Edition, Firefox, FoxyProxy, PortSwigger CA certificate |
| Skills demonstrated | Proxy setup, scope management, HTTPS interception, site-map enumeration, request interception and modification, reflected XSS testing |
| Verdict | Reflected XSS confirmed in the support form email field on `10.48.158.234` |

## Objective

To learn and validate basic Burp Suite proxy workflows:

- Launch Burp Suite Community Edition.
- Configure a browser to route traffic through Burp, using FoxyProxy or Burp's built-in browser.
- Intercept and modify HTTP requests.
- Populate the Target site map.
- Set a scope to limit captured traffic.
- Import the PortSwigger CA certificate to inspect HTTPS.
- Perform a simple reflected XSS test through intercepted form data.

## Tools Used

- Burp Suite Community Edition (Dashboard, Proxy, Target, Site map, Scope, Repeater)
- Firefox
- FoxyProxy (proxy `127.0.0.1:8080`)
- PortSwigger CA certificate from `http://burp/cert`

## What I Did

### 1. Started Burp Suite and checked the main interface and settings

I started Burp Suite Community Edition and reached the main interface. The Dashboard, Proxy, and Target tabs were accessible after clicking Start Burp.

I checked Burp Settings to understand User options and Project options. I located options such as Sessions, Updates, Hotkeys, and Client TLS Certificates. Toggling the Type filter in Settings shows which settings persist. Community Edition does not persist project settings between sessions.

### 2. Configured the browser proxy with FoxyProxy

I configured FoxyProxy to send browser traffic through Burp at `127.0.0.1:8080`. I turned Intercept on in Burp Proxy and verified that the browser's requests appeared in Burp.

Common mistakes at this step are a wrong IP address or port, or leaving Intercept off.

### 3. Added the target to scope

I added the target application to the Burp Target scope. In the site map, I right-clicked the host `http://10.48.158.234/` and selected **Add to scope**.

I also enabled the Proxy interception condition "URL is in target scope". This stops unrelated traffic from cluttering Proxy history and the site map.

![](../cyber-security-101/assets/Pasted%20image%2020260819215443.png)
*Figure: Adding http://10.48.158.234/ to scope from the Target site map.*

### 4. Imported the Burp CA certificate for HTTPS

I downloaded the PortSwigger CA certificate from `http://burp/cert` and imported it into Firefox. I marked it as trusted for website identification.

This lets Burp intercept HTTPS traffic without browser TLS warnings. If the trust checkbox is forgotten, the browser keeps showing TLS warnings.

### 5. Used the Target site map to find endpoints

I browsed the target application so Burp could populate the Target site map. The site map for host `10.48.158.234` showed these paths:

- `/`
- `/5yjR2GLcoGoij2ZK`
- `/about`
- `/assets`
- `/contact`
- `/privacy`
- `/products`
- `/ticket`

The unusual endpoint mentioned in the room tasks was `/5yjR2GLcoGoij2ZK`. Selecting it showed a `GET` request to that path, with status code 200, length 215, and MIME type text. The request had `Referer: http://10.48.158.234/ticket/`.

![](../cyber-security-101/assets/Pasted%20image%2020260819215238.png)
*Figure: Target site map showing the unusual endpoint /5yjR2GLcoGoij2ZK and its GET request.*

### 6. Intercepted the support form request

I submitted the support form and intercepted the POST request to `/ticket` in Burp Proxy. The form data in the intercepted request was:

```text
email=pentester%40example.thm&content=test+attack
```

Here, `%40` is the URL-encoded form of `@`, and `test+attack` is the message content.

![](../cyber-security-101/assets/Pasted%20image%2020260819215348.png)
*Figure: Intercepted POST data to /ticket with the normal email value.*

### 7. Tested reflected XSS through the email field

I changed the email field in the intercepted request to an XSS payload, URL-encoding it where needed, and forwarded the modified request. The payload placed in the email field was:

```text
email=<script>alert("Succ3ssful XSS")</script>&content=test+attack
```

Forwarding this request triggered the reflected XSS in the lab. This showed that the email input was reflected without proper handling, and that request manipulation through Burp Proxy can validate input-handling weaknesses.

![](../cyber-security-101/assets/Pasted%20image%2020260819215412.png)
*Figure: Modified POST data with the XSS payload in the email field.*

**Verdict: reflected XSS confirmed.** The support form reflected the email field without proper handling.

### Setup evidence

- Burp Suite Community: Dashboard, Proxy, and Target tabs accessible after Start Burp. Settings split into User options and Project options (Type filter shows which); Community Edition does not persist project settings between sessions.
- FoxyProxy pointed at `127.0.0.1:8080` with Intercept on: browser requests appeared in Burp Proxy. Wrong IP/port or Intercept off are the common failure points.
- Scope: host `http://10.48.158.234/` added to Target scope, with the Proxy condition "URL is in target scope" enabled. This kept Proxy history and the site map free of unrelated traffic.
- HTTPS: PortSwigger CA certificate from `http://burp/cert` imported into Firefox and trusted for website identification. Without that trust checkbox, TLS warnings remain.

### Enumeration evidence

- Site map for `10.48.158.234`: `/`, `/5yjR2GLcoGoij2ZK`, `/about`, `/assets`, `/contact`, `/privacy`, `/products`, `/ticket`.
- The unusual endpoint was `/5yjR2GLcoGoij2ZK`: `GET` request, status 200, length 215, MIME type text, `Referer: http://10.48.158.234/ticket/`.

### XSS evidence

- Normal intercepted request: `POST /ticket` with `email=pentester%40example.thm&content=test+attack` (`%40` is URL-encoded `@`).
- Modified request: `email=<script>alert("Succ3ssful XSS")</script>&content=test+attack`.
- Forwarding the modified request triggered the reflected XSS alert in the lab. The email input was reflected without proper handling, so input validation on that field failed.

## Skills Demonstrated

- Burp Suite setup: proxy listener, FoxyProxy configuration, and Intercept control.
- Scope management to limit captured traffic to the target.
- CA certificate import and trust for HTTPS interception.
- Target site-map enumeration to find hidden or unusual endpoints.
- Manual request interception and modification to test input handling.
- Reflected XSS validation with a controlled payload in a lab target.

## What I Learned

- The basic workflow is: launch Burp, configure the browser proxy, confirm interception, add the target to scope, import the CA certificate for HTTPS, use Proxy and the site map to enumerate, then modify requests to test for vulnerabilities.
- Scope management is essential. It keeps Proxy history and the site map readable during testing.
- The browser must trust the Burp CA certificate to inspect HTTPS traffic without misleading warnings.
- Intercepting and editing requests is a practical way to test input validation. I must remember to URL-encode values when needed.
- Burp's built-in tools — Proxy, Repeater, and Site map — give a repeatable workflow for manual testing. Practice makes this faster and more confident.

## Conclusion

These steps gave me a solid foundation for manual web application testing with Burp Suite. I set up the proxy, controlled the scope, imported the CA certificate, enumerated the application through the site map, and confirmed a reflected XSS weakness by modifying an intercepted request. My next steps are to practise repeated request modification in Repeater, try payload variations with Intruder where available, and reinforce scope and CA management in more labs.
