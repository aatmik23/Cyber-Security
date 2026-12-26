# Nmap Timing and Performance

## Overview

Running a scan at normal speed can trigger an IDS. An Intrusion Detection System (IDS) is a system that detects unauthorised network and system intrusions, such as unauthorised devices connected to the local network or unauthorised users accessing a system or modifying a file. Nmap timing options control how fast and how parallel a scan runs.

## Key Concepts

### Timing Templates

The templates are paranoid (0), sneaky (1), polite (2), normal (3), aggressive (4), and insane (5). Use `-T0` (or `-T 0`) or `-T paranoid` to opt for the slowest timing.

### Parallel Probes

The number of parallel probes can be controlled with `--min-parallelism <numprobes>` and `--max-parallelism <numprobes>`. These set the minimum and maximum number of TCP and UDP port probes active simultaneously for a host group.

- **1 probe** = one worker checking one door at a time.
- **100 probes** = 100 workers checking 100 doors simultaneously.

### Packet Rate

`--min-rate <number>` and `--max-rate <number>` control the minimum and maximum rates at which Nmap sends packets. For example, Nmap will limit itself to **500 packets per second**. The total packet rate is about **1000 packets/sec** across all 10 hosts, not **1000 packets/sec per host**.

### Host Timeout

`--host-timeout <time>` sets the **maximum amount of time Nmap will spend scanning one host**.

```shell-session
nmap --host-timeout 30s 192.168.1.10
```

If that host has not finished scanning within **30 seconds**, Nmap gives up on it and moves to the next host.

### Summary

| Option | Explanation |
| --- | --- |
| `-T<0-5>` | Timing template – paranoid (0), sneaky (1), polite (2), normal (3), aggressive (4), and insane (5) |
| `--min-parallelism <numprobes>` and `--max-parallelism <numprobes>` | Minimum and maximum number of parallel probes |
| `--min-rate <number>` and `--max-rate <number>` | Minimum and maximum rate (packets/second) |
| `--host-timeout` | Maximum amount of time to wait for a target host |

## Key Takeaways

- Slower timing templates are quieter. Faster templates finish sooner but are easier to detect.
- Parallelism, packet rate, and host timeout give fine control over scan speed.
