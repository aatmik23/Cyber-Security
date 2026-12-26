# Elastic Stack Overview

## Overview

The Elastic Stack collects, processes, stores and visualises log data. It has four main parts: Beats, Logstash, Elasticsearch and Kibana. Data flows from Beats through Logstash into Elasticsearch, and Kibana displays it.

## Key Concepts

- **Beats:** Collect data from multiple agents. For example, Winlogbeat collects Windows event logs, and Packetbeat collects network traffic flows.
- **Logstash:** Collects data from Beats, ports or files. It parses and normalises the data into field-value pairs and stores it in Elasticsearch.
- **Elasticsearch:** Acts as a database. It is used to search and analyse the stored data.
- **Kibana:** Displays and visualises the data stored in Elasticsearch. The data can be shaped into visualizations, time charts and infographics.

![](../../../cyber-security-101/assets/Pasted%20image%2020260828132556.png)
*Figure: Elastic Stack data flow: Beats collect, Logstash processes, Elasticsearch stores, and Kibana visualises.*

## Key Takeaways

- Beats collect, Logstash processes, Elasticsearch stores and searches, and Kibana visualises.
- Normalising logs into field-value pairs makes them searchable.
