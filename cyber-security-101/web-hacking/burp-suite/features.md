# Burp Suite Features

## Overview

Burp Suite is made of separate modules. Each module has one main job in web application testing.

## Key Concepts

- **Proxy:** Intercepts and modifies requests and responses while interacting with a web application.
- **Repeater:** Captures a request and lets the tester modify and resend it many times. This is useful when crafting payloads by trial and error, for example in SQL injection testing, or when testing one endpoint for vulnerabilities.
- **Intruder:** Sends many requests to an endpoint. It is commonly used for brute-force attacks and for fuzzing endpoints.
- **Decoder:** Transforms data. It can decode captured information or encode a payload before it is sent to the target. Other services can do this, but using Decoder inside Burp is efficient.
- **Comparer:** Compares two pieces of data at word level or byte level.
- **Sequencer:** Tests whether values that should be random, such as session tokens, authentication tokens or other IDs, are actually unpredictable.

## Key Takeaways

- Proxy is for live interception. Repeater is for manual resending.
- Intruder is for many automated requests.
- Decoder, Comparer and Sequencer support analysis of the data captured by the other tools.
