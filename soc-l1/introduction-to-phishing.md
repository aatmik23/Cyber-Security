# Introduction to Phishing: Alert Investigation Practical

## Objective

Investigate four phishing-related alerts. For each alert, check the email, search the SIEM to see whether the user clicked the URL, check the domain or IP with TryDetectThis, and classify the alert as a true positive or false positive with a case report.

## Tools Used

- Alert queue
- SIEM (Elastic Discover)
- TryDetectThis URL/IP security check
- Company information and asset inventory

## What I Did

1. Picked up each alert from the alert queue and read its details.
2. Searched the SIEM for the sender, recipient, URL or source IP.
3. Checked the domain, URL or destination IP in TryDetectThis.
4. Wrote a case report with the classification and the reason.

## Findings

### Alert 1: Inbound Email with Suspicious External Link (Medium)

The alert queue showed 4 incoming alerts. The first was alert 8814, "Inbound Email Containing Suspicious External Link", medium severity, type phishing.

![](../cyber-security-101/assets/Pasted%20image%2020260825234402.png)
*Figure: Alert queue with alert 8814, a medium-severity phishing alert.*

The email subject was "Action Required: Finalize Your Onboarding Profile". The sender was `onboarding@hrconnex.thm` and the recipient was `j.garcia@thetrydaily.thm`. There was no attachment. The content asked the user to click a link to set up her profile.

![](../cyber-security-101/assets/Pasted%20image%2020260825234519.png)
*Figure: Alert 8814 details: onboarding email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm.*

I checked in the SIEM whether the user clicked the URL. Searching the sender showed the email events, with no sign that the user clicked the link.

![](../cyber-security-101/assets/Pasted%20image%2020260826004138.png)
*Figure: SIEM search for onboarding@hrconnex.thm showing the email events.*

TryDetectThis showed the domain `hrconnex.thm` is **clean**, so this is a false positive.

![](../cyber-security-101/assets/Pasted%20image%2020260826004643.png)
*Figure: TryDetectThis check for hrconnex.thm. Status: clean.*

Company information confirmed the recipient: Julia Garcia, Content team, `j.garcia@thetrydaily.thm`, host win-3452, IP 10.20.2.8.

![](../cyber-security-101/assets/Pasted%20image%2020260826005031.png)
*Figure: Company information confirming Julia Garcia, her host win-3452 and IP 10.20.2.8.*

The case report for event 8814 classified the incident as a **false positive**. The URL was not clicked and showed clean on TryDetectThis.

![](../cyber-security-101/assets/Pasted%20image%2020260826005700.png)
*Figure: Case report for 8814, classified as false positive.*

### Alert 2: Access to Blacklisted External URL Blocked by Firewall (High)

The second alert was high severity: alert 8816, "Access to Blacklisted External URL Blocked by Firewall". The source IP was 10.20.2.17, the URL was `http://bit.ly/3sHkX3da12340`, and the action was blocked.

![](../cyber-security-101/assets/Pasted%20image%2020260826112320.png)
*Figure: Alert 8816, high severity. Firewall blocked access to a blacklisted bit.ly URL.*

TryDetectThis confirmed the URL `http://bit.ly/3sHkX3da12340` is **malicious**.

![](../cyber-security-101/assets/Pasted%20image%2020260826112814.png)
*Figure: TryDetectThis check for the bit.ly URL. Status: malicious.*

In the SIEM, searching 10.20.2.17 showed the blocked request to the bit.ly URL. This confirms the user did click the link, and the firewall blocked the connection.

![](../cyber-security-101/assets/Pasted%20image%2020260826113520.png)
*Figure: SIEM search for 10.20.2.17 showing the blocked bit.ly request.*

The case report classified this as a **true positive** and escalated it. The affected user was Hannah Harris, Human Resources, `h.harris@thetrydaily.thm`, host win-3457, IP 10.20.2.17. The reason for escalation included possible training for the user.

![](../cyber-security-101/assets/Pasted%20image%2020260826120446.png)
*Figure: Case report classifying the blocked malicious URL as a true positive for Hannah Harris.*

### Alert 3: Amazon Package Delivery Email

The third alert was an inbound email with subject "Your Amazon Package Couldn't Be Delivered – Action Required". The sender was `urgents@amazon.biz` and the recipient was `h.harris@thetrydaily.thm`. The content asked the user to confirm shipping information by clicking the same bit.ly link.

![](../cyber-security-101/assets/Pasted%20image%2020260826114321.png)
*Figure: Third alert: Amazon delivery email from urgents@amazon.biz to h.harris@thetrydaily.thm.*

Searching the bit.ly URL in the SIEM for this alert returned no results in the selected time range.

![](../cyber-security-101/assets/Pasted%20image%2020260826114113.png)
*Figure: SIEM search for the bit.ly URL returns no matching results.*

Searching the sender showed the single email event from `urgents@amazon.biz` to `h.harris@thetrydaily.thm`.

![](../cyber-security-101/assets/Pasted%20image%2020260826114141.png)
*Figure: SIEM result showing the email event from urgents@amazon.biz.*

TryDetectThis showed `amazone.biz` as **clean**.

![](../cyber-security-101/assets/Pasted%20image%2020260826114238.png)
*Figure: TryDetectThis check for amazone.biz. Status: clean.*

The recorded closure classified this alert as a **false positive**, because the URL was not clicked in this case and `amazone.biz` showed clean on TryDetectThis. The related entity was Hannah Harris, win-3457, 10.20.2.17.

![](../cyber-security-101/assets/Pasted%20image%2020260826114926.png)
*Figure: Closure rationale classifying the Amazon email alert as false positive.*

### Alert 4: Unusual Sign-In Activity Email

The fourth alert was an inbound email with subject "Unusual Sign-In Activity on Your Microsoft Account". The sender was `no-reply@m1crosoftsupport.co` and the recipient was `c.allen@thetrydaily.thm`. The content claimed an unusual sign-in from Lagos, Nigeria, and asked the user to review activity through a link. The sender domain uses "m1crosoft" with the number 1, which is a lookalike of Microsoft.

![](../cyber-security-101/assets/Pasted%20image%2020260826114836.png)
*Figure: Fourth alert: Microsoft sign-in email from no-reply@m1crosoftsupport.co to c.allen@thetrydaily.thm.*

In the SIEM, searching `c.allen@thetrydaily.thm` showed the email events and the document fields, including the sender and subject.

![](../cyber-security-101/assets/Pasted%20image%2020260826120730.png)
*Figure: SIEM search for c.allen@thetrydaily.thm showing the email document.*

TryDetectThis showed `m1crosoft.support.co` as **clean**. A clean domain result alone does not clear this alert, so I checked the actual connection.

![](../cyber-security-101/assets/Pasted%20image%2020260826120930.png)
*Figure: TryDetectThis check for m1crosoft.support.co. Status: clean.*

The SIEM showed a connection from source IP 10.20.2.25 to the Microsoft-support lookalike URL, with action **allowed** by the Allow-Internet rule. This means the link was clicked and the connection was not blocked.

![](../cyber-security-101/assets/Pasted%20image%2020260826121612.png)
*Figure: SIEM result showing the lookalike URL connection was allowed from 10.20.2.25.*

The destination IP for the connection was **45.148.10.131**.

![](../cyber-security-101/assets/Pasted%20image%2020260826122306.png)
*Figure: SIEM fields showing destination IP 45.148.10.131.*

TryDetectThis confirmed 45.148.10.131 is **malicious**. So even though the domain check was clean, the destination IP was malicious and the user reached it. This alert is a true positive that needs escalation.

![](../cyber-security-101/assets/Pasted%20image%2020260826122207.png)
*Figure: TryDetectThis check for 45.148.10.131. Status: malicious.*

## What I Learned

- Always check in the SIEM whether the user clicked the URL. A click changes the verdict.
- Check both the domain and the destination IP. One can be clean while the other is malicious.
- Lookalike sender domains, such as `m1crosoftsupport.co`, are a strong phishing sign.
- A firewall block does not make an alert a false positive. If the URL is malicious and the user clicked, it is a true positive.
- Every classification needs a case report with time, affected entities and the reason.

## Conclusion

Of the four alerts, the onboarding email and the Amazon email were recorded as false positives because the URLs were not clicked and checked clean. The blacklisted bit.ly URL was a true positive: Hannah Harris clicked it and the firewall blocked a malicious link. The Microsoft lookalike email was also a true positive: the connection was allowed to a malicious destination IP.
