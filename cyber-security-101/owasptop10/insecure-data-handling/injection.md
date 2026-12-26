# Injection

## Overview

Injection occurs when an application takes user input and mishandles it. Instead of processing the input securely, the application passes it directly into a system that can execute commands or queries. Examples of such systems are a database, a shell, and a templating engine.

## Key Concepts

Classic examples of injection include:

- **SQL Injection:** input is passed into a database query.
- **Command Injection:** input is passed into a system command.
- **AI Prompts:** input is blended into a prompt sent to an AI model.
- **Server Side Template Injection (SSTI):** input is passed into a server-side template.

In each case, the problem is the same. User input is treated as part of a command, query, prompt, or template instead of as plain data.

![Classic examples of injection](../../assets/Pasted%20image%2020260823135911.png)

*Figure: Classic injection examples: SQL injection, command injection, AI prompts, and SSTI.*

## Key Takeaways

- Injection happens when untrusted input reaches an interpreter, such as a database, shell, or template engine.
- The input must be processed securely and kept separate from commands and queries.
- SQL injection, command injection, prompt injection, and SSTI are all forms of the same root problem.
