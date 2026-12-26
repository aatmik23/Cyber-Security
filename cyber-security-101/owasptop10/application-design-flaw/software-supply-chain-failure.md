# Software Supply Chain Failures

## Objective

Understand how compromised or unverified components put an application at risk, and check what the lab API returned when it was sent a debug request.

Software supply chain failures happen when applications rely on components, libraries, services, or models that are compromised, outdated, or improperly verified. These weaknesses are not in your own code. They are in the software and tools you depend on. Attackers exploit these weak links to inject malicious code, bypass security, or steal sensitive data.

## Tools Used

- Linux terminal
- `curl`

## What I Did

1. I reviewed the common patterns of supply chain failure. These include unverified or unmaintained libraries and dependencies, automatically installing updates without verification, and over-reliance on third-party AI models without monitoring or auditing. They also include insecure build pipelines or CI/CD processes that allow tampering, poor licence or provenance tracking for components, and no monitoring for vulnerabilities in dependencies after deployment.

![Common patterns of software supply chain failure](../../assets/Pasted%20image%2020260822234408.png)

*Figure: Common supply chain failure patterns, including unverified dependencies and insecure build pipelines.*

2. I reviewed how to protect the supply chain. All third-party components, libraries, and AI models should be verified before use. Dependencies should be monitored and patched regularly. Software updates and packages should be signed, verified, and audited. CI/CD pipelines and build processes should be locked down to prevent tampering. Provenance and licensing should be tracked for all dependencies. Runtime monitoring should watch for unusual behaviour from dependencies or AI components. Supply chain threat modelling should be integrated into the SDLC, including testing, deployment, and update workflows.

![How to protect the software supply chain](../../assets/Pasted%20image%2020260822234417.png)

*Figure: Supply chain protection guidance, including verification, signing, and pipeline security.*

3. I sent a POST request to the lab API with a JSON body asking for debug data:

```bash
curl -X POST -d '{"data":"debug"}' -H "Content-Type: application/json" http://10.48.157.98:5003/api/process
```

4. The response contained sensitive fields. These included an `admin_token`, an `internal_secret`, a `version` value, and the lab flag.

![API response exposing an admin token and internal secret](../../assets/Pasted%20image%2020260822235931.png)

*Figure: The API response to the debug request, exposing an admin token, an internal secret, and the flag.*

## Findings

- A simple debug request returned internal secrets that should never be exposed to a client.
- The response included an admin token and an internal secret key, along with the application version.
- Exposing debug data in this way gives an attacker material that can be used to bypass security.

## What I Learned

- Every dependency and component is part of the attack surface, not only the code I write myself.
- Components, updates, and AI models must be verified, monitored, and patched.
- Debug features and internal secrets must never be reachable through a public API.

## Conclusion

Supply chain security means trusting nothing by default. Verification, monitoring, and locked-down build pipelines protect the application and the components it depends on.
