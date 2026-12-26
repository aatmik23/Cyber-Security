# Security Misconfiguration

## Objective

Understand how unsafe configuration exposes a system, and check how a verbose error message in the lab application leaks sensitive information.

Security misconfigurations happen when systems, servers, or applications are deployed with unsafe defaults, incomplete settings, or exposed services. These are not code bugs. They are mistakes in how the environment, software, or network is set up. They create easy entry points for attackers.

## Tools Used

- Web browser

## What I Did

1. I reviewed the common patterns of security misconfiguration. These include default credentials or weak passwords left unchanged, unnecessary services or endpoints exposed to the internet, and misconfigured cloud storage or permissions, such as S3, Azure Blob, or GCP buckets. They also include unrestricted API access, missing authentication or authorisation, verbose error messages that expose stack traces or system details, outdated software with known vulnerabilities, and exposed AI/ML endpoints without proper access controls.

![Common patterns of security misconfiguration](../../assets/Pasted%20image%2020260822232841.png)

*Figure: Common misconfiguration patterns, including default credentials and verbose error messages.*

2. I reviewed how to prevent these problems. The guidance is to harden default configurations and remove unused features or services. Strong authentication and least privilege should be enforced across all systems. Network exposure should be limited, and sensitive resources should be segmented. Software, frameworks, and containers should be kept up to date with patches. Stack traces and system information should be hidden from error messages. Cloud configurations and permissions should be audited regularly. AI endpoints and automation services should have proper access controls and monitoring. Configuration reviews and automated security checks should be integrated into the deployment pipeline.

![How to prevent security misconfiguration](../../assets/Pasted%20image%2020260822232856.png)

*Figure: Prevention guidance, including hardened defaults, least privilege, and hiding stack traces.*

3. I requested the lab API endpoint for a user named `admin`:

```text
http://10.48.157.98:5002/api/user/admin
```

4. The API returned a JSON response. It contained `debug_info`, an error message, and a full traceback. The traceback showed the file and line that raised the error. The error message also contained the lab flag.

![Verbose API error exposing a traceback and flag](../../assets/Pasted%20image%2020260822234216.png)

*Figure: The API response to an invalid user ID, exposing debug information, a traceback, and the flag.*

## Findings

- The application returned debug information to the client.
- The error message and traceback exposed internal details, including the source file path and line number.
- Sensitive data, the flag, was included in the error output.

## What I Learned

- Verbose errors are a security misconfiguration. They give attackers useful information about the system.
- Error messages shown to users should be generic. Stack traces and system details should stay in server-side logs.
- Safe defaults, least privilege, and regular configuration audits prevent many of these problems.

## Conclusion

This lab showed how one misconfigured error response can leak internal details and sensitive data. Hiding debug output is a basic but important hardening step.
