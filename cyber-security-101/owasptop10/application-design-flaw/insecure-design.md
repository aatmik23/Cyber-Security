# Insecure Design

## Overview

Insecure design happens when flawed logic or architecture is built into a system from the start. These flaws come from skipped threat modelling, missing design requirements or reviews, or accidental errors.

AI assistants make insecure design worse. Developers often assume that models are safe, correct, or predictable. They may also assume the code a model produces is flaw-free. When an AI system can generate queries, write code, or classify users without limits, the risk is built into the design. This leads to poor architectural patterns.

## Key Concepts

Common insecure designs include:

- Weak business logic controls, such as recovery or approval flows.
- Flawed assumptions about user or model behaviour.
- AI components with unchecked authority or access.
- Missing guardrails for LLMs and automation agents.
- Test or debug bypasses left in production.
- No consistent abuse-case review or AI threat modelling.

![Common insecure designs](../../assets/Pasted%20image%2020260823112548.png)

*Figure: Common insecure designs, including weak business logic and missing guardrails for AI components.*

Prompt injection is one example. It occurs when user input is blended with system prompts. This allows attackers to hijack the context or extract hidden data.

To design securely:

- Treat every model as untrusted until proven otherwise.
- Validate and filter all model inputs and outputs.
- Separate system prompts from user content.
- Keep sensitive data out of prompts unless it is absolutely needed, and protect it with strict controls.
- Require human review for high-risk AI actions.
- Log model provenance, monitor behaviour, and apply differential privacy for sensitive data.
- Include AI-specific threat modelling for prompt attacks, inference risks, agent misuse, and supply chain compromise throughout the design process.
- Build threat modelling into every stage of development, not just the start.
- Define clear security requirements for each feature before implementation.
- Apply the principle of least privilege across users, APIs, and services.
- Ensure proper authentication, authorisation, and session management across the system.
- Keep dependencies, third-party components, and supply chain sources verified and up to date.
- Continuously monitor and test the system for logic flaws, abuse paths, and emergent risks as new features or AI components are added.

![How to design securely](../../assets/Pasted%20image%2020260823115639.png)

*Figure: Secure design guidance, covering model trust, prompt separation, least privilege, and continuous testing.*

## Key Takeaways

- Insecure design is a flaw in logic or architecture, not only a coding mistake.
- Threat modelling and security requirements must be part of the design from the start.
- AI components need limits, guardrails, and human review for high-risk actions.
- Least privilege and continuous testing reduce the risk from new features and components.
