# Authentication Methods in Active Directory

## Overview

All credentials are stored in the Domain Controllers. Two protocols can be used for network authentication in Windows domains:

- **Kerberos:** used by any recent version of Windows. This is the default protocol in any recent domain.
- **NetNTLM:** a legacy authentication protocol kept for compatibility purposes.

Most networks will have both protocols enabled.

## Key Concepts

### Kerberos Authentication

In Kerberos, the user is assigned a ticket. The user sends their username and a timestamp, encrypted using a key derived from their password, to the **Key Distribution Center (KDC)**.

The KDC sends back a **Ticket Granting Ticket (TGT)**. The TGT allows the user to request additional tickets to access specific services. This means users can request service tickets without passing their credentials every time they connect to a service.

A session key is given to the user along with the TGT. The TGT is encrypted with the **krbtgt** account's password hash. The encrypted TGT includes a copy of the session key as part of its contents.

![Requesting a Ticket Granting Ticket from the KDC](../assets/Pasted%20image%2020260801201558.png)

*Figure: Kerberos step 1 and 2 — the client requests a TGT, and the KDC responds with the TGT and a session key.*

When the user wants to access a service, such as a website or database, they request a **Ticket Granting Service (TGS)** ticket from the KDC. A TGS ticket allows connection only to the specific service.

For this request, the user sends their username and a timestamp encrypted using the session key, along with the TGT and the **Service Principal Name (SPN)**. The SPN identifies the service and the service name, for example `MSSQL/SRV`.

The KDC responds with the TGS ticket and a service session key. The service session key is used to access the service.

![Requesting a service ticket from the KDC](../assets/Pasted%20image%2020260801202454.png)

*Figure: Kerberos step 3 and 4 — the client requests a TGS ticket for an SPN, and the KDC responds with the TGS and a service session key.*

Finally, the client authenticates to the service. It sends the username and a timestamp, encrypted with the service session key, together with the TGS ticket.

![Authenticating to the service with a TGS ticket](../assets/Pasted%20image%2020260801202607.png)

*Figure: Kerberos step 5 — the client presents the TGS ticket to authenticate to the service.*

### NetNTLM Authentication

In NetNTLM, the server generates a random number and sends it as a challenge to the client. The client combines their password hash with the challenge, and other known data, to generate a response. The client sends the response back to the server for verification.

The full flow is:

1. The client sends an authentication request to the server.
2. The server sends back an NTLM challenge.
3. The client combines the NTLM hash with the challenge to build the response, and sends the NTLM response.
4. The server sends the challenge and response to the Domain Controller.
5. The Domain Controller checks the response and replies to the server: allow or deny authentication.
6. The server passes the allow or deny decision to the client.

![NetNTLM challenge and response flow](../assets/Pasted%20image%2020260801202939.png)

*Figure: The NetNTLM flow between the client, the server, and the Domain Controller.*

### Why No Password or Hash Is Transferred

The NetNTLM part was confusing at first, because no password and no hash are transferred. The reason is that both sides already know the same secret.

When the account was created:

```text
Password = <redacted>
```

Windows stored the hash of the password. Both the client and the server have access to the same hash:

```text
Client                      Server
------                      ------
Hash = XYZ123               Hash = XYZ123
```

The hash is never exchanged during login.

**Step 1: The server sends a challenge.** The server says the challenge is 25 and sends 25 to the client:

```text
Client <---------------- Server
        Challenge = 25
```

**Step 2: The client calculates an answer.** Imagine, as a simplified example and not the real NTLM algorithm, that the rule is:

```text
Response = Hash + Challenge
```

The client computes `XYZ123 + 25 = ABC999` and sends the response `ABC999`.

**Step 3: The server calculates the expected answer.** The server already knows the hash and the challenge, so it performs the same calculation and also gets `ABC999`. It compares the two values. They match, so the login is successful.

## Key Takeaways

- Kerberos is the default protocol in recent Windows domains. NetNTLM is a legacy protocol kept for compatibility.
- In Kerberos, the TGT is used to request service tickets, so credentials are not passed for every service.
- The TGT is encrypted with the krbtgt account's password hash.
- In NetNTLM, the password and hash are never transferred. The client proves knowledge of the hash by answering a challenge.
