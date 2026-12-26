# Trees, Forests, and Trusts

## Overview

A Windows domain can be split into subdomains. Several domains can also be joined together. This note covers trees, forests, and the trust relationships between domains.

## Key Concepts

### Trees

If the `thm.local` domain was split into two subdomains for UK and US branches, a tree could be built with a root domain of `thm.local` and two subdomains called `uk.thm.local` and `us.thm.local`. Each domain has its own Domain Controller, such as DC-ROOT, DC-UK, and DC-US.

![A domain tree with UK and US subdomains](../assets/Pasted%20image%2020260801204018.png)

*Figure: A tree with root domain thm.local and subdomains uk.thm.local and us.thm.local, each with its own DC.*

IT people from the UK will have their own DC. Policies can also be configured independently for each domain in the tree.

The **Enterprise Admins** group grants a user administrative privileges over all of an enterprise's domains.

### Forests

The union of several trees with different namespaces into the same network is known as a **forest**. For example, if another company is acquired, the two companies' trees can be joined in a forest.

### Trust Relationships

Users in one domain may need resources in another. For example, THM UK might need to access a shared file on one of MHT ASIA's servers. For this to happen, domains arranged in trees and forests are joined together by **trust relationships**.

One relationship that can be established is a **one-way trust relationship**. In a one-way trust, if Domain AAA trusts Domain BBB, a user on BBB can be authorised to access resources on AAA. The trust direction and the access direction are opposite. Domain AAA trusts Domain BBB, and users from BBB access the fileserver in AAA.

![One-way trust between Domain AAA and Domain BBB](../assets/Pasted%20image%2020260801204537.png)

*Figure: A one-way trust — Domain AAA trusts Domain BBB, so users from BBB can access resources in AAA.*

**Two-way trust relationships** can also be made. They allow both domains to mutually authorise users from the other. By default, joining several domains under a tree or a forest forms a two-way trust relationship.

A trust does not automatically grant access to all resources on other domains. Access still has to be authorised.

## Key Takeaways

- A tree is a root domain with subdomains in the same namespace.
- A forest joins several trees with different namespaces.
- Trust relationships let users in one domain be authorised for resources in another.
- In a one-way trust, the trusting domain holds the resources, and users from the trusted domain access them.
- A trust alone does not grant access to every resource.
