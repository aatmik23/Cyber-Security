# Proxying HTTPS — Intercepted Request and Reflected XSS

## Objective

Use the Burp Proxy to intercept a form submission, decode and edit the selected text, and confirm that the modified value is reflected back by the application.

> Note: the screenshots in this note show the intercepted `/ticket` request and the XSS result. They do not show the HTTPS certificate steps. Those steps are covered in the Burp Suite case study note.

## Tools Used

- Burp Suite Proxy (Intercept)
- A web browser

## What I Did

1. Intercepted the request to `http://10.48.158.234/ticket/`. The body contained `email=pentester%40example.thm&content=test+attack`.

![](../../assets/Pasted%20image%2020260819213840.png)
*Figure: The intercepted request body, with the email value selected.*

2. Selected the email value and pressed `Ctrl+U` on the selected part to work with its encoded form.

![](../../assets/Pasted%20image%2020260819213859.png)
*Figure: The request body after the email value was replaced with a script payload.*

3. Checked the selected text in the decoder view. The selected text was shown decoded from URL encoding as a script tag that calls `alert("Succ3ssful XSS")`, with **Cancel** and **Apply changes** options.

![](../../assets/Pasted%20image%2020260819214042.png)
*Figure: The selected-text decoder showing the payload decoded from URL encoding.*

4. Applied the change and forwarded the request. The browser then showed an alert from `10.48.158.234` with the message "Succ3ssful XSS".

![](../../assets/Pasted%20image%2020260819214126.png)
*Figure: The browser alert confirming the reflected XSS executed.*

## Findings

- The email field value was reflected by the application without safe encoding.
- Editing the intercepted request was enough to inject the script payload.
- The alert box confirmed that the payload executed in the browser.

## What I Learned

- Intercepted form data can be decoded, edited and re-encoded before forwarding.
- `Ctrl+U` on a selected part helps when working with URL-encoded values.
- A reflected alert is clear proof of a reflected XSS in this lab.

## Conclusion

Proxy interception plus careful editing of one form field confirmed the reflected XSS. The same method can be used to test other input fields for weak validation.
