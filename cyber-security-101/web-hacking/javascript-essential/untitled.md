# JavaScript Essentials — Dialogs, Minification and Obfuscation

## Overview

This note covers three small JavaScript topics: browser dialog functions, minification and obfuscation.

## Key Concepts

- **Dialog functions:** `prompt()` asks the user for input. `alert()` shows a message. `confirm()` asks a yes/no question.

## Practical Steps / Commands

```javascript
name = prompt("What is your name?");
alert("Hello " + name);
```

```javascript
confirm("Are you sure?");
```

- **Minification:** Minification compresses JavaScript files by removing unnecessary characters such as spaces, line breaks and comments. Variable names may also be shortened. This reduces file size and improves page loading time, especially in production.
- **Obfuscation:** Obfuscation makes JavaScript harder to understand, often by adding unwanted or confusing code. The screenshot shows the Code Beautify JavaScript Obfuscator turning a small `hi()` function into dense, unreadable code.

![](../../assets/Pasted%20image%2020260818205019.png)
*Figure: The Code Beautify JavaScript Obfuscator, with readable input on the left and obfuscated output on the right.*

The tool used is available at https://codebeautify.org/javascript-obfuscator

## Key Takeaways

- `prompt`, `alert` and `confirm` are simple built-in browser dialogs.
- Minification is for smaller, faster files. Obfuscation is for harder-to-read code.
- Obfuscated code still runs in the browser, so it is not a security control by itself.
