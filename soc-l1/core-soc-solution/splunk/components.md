# Splunk Components

## Overview

Splunk has three main components: Forwarder, Indexer and Search Head. They work together to collect, process, store and search data.

## Key Concepts

### Splunk Forwarder

The forwarder collects data from log sources and sends it to the Splunk Indexer. It is a lightweight agent installed on the endpoint to be monitored. It uses few resources, so it does not affect the endpoint's performance. Key data sources include:

- Web servers generating web traffic
- Windows machines generating Windows Event Logs, PowerShell and Sysmon data
- Linux hosts generating host-centric logs
- Databases generating DB connection requests, responses and errors

![](../../../cyber-security-101/assets/Pasted%20image%2020260827204808.png)
*Figure: Splunk Forwarder description and its key data sources.*

### Splunk Indexer

The Indexer processes the data it receives from forwarders. It parses and normalises the data into field-value pairs, categorises it, and stores the results as events. This makes the processed data easy to search and analyse.

### Splunk Search Head

The Search Head is where users search the indexed logs, inside the **Search & Reporting App**. Searches use SPL (Search Processing Language), a powerful query language for searching indexed data. When a user performs a search, the request goes to the indexer and the relevant events return as field-value pairs.

## Key Takeaways

- Forwarder collects, Indexer processes and stores, Search Head searches.
- Normalising data into field-value pairs is what makes Splunk searches work.
