# Tcpdump Basic Packet Capture

## Overview

Tcpdump captures packets on a network interface. It can save packets to a file, read them back, limit the count, and control name resolution and verbosity.

## Key Concepts

### Specify the Network Interface

- `-i INTERFACE` selects which network to listen on.
- `-i any` listens on all interfaces.
- `-i eth0` listens on the `eth0` interface. `eth0` is the **name of a network interface** (network adapter) in Linux.
- `ip address show` (or merely `ip a s`) lists the available network interfaces. In these notes, one network card, `ens5`, was seen.

### Save, Read, and Count

- Saving to a file is done with `-w FILE`. The `.pcap` file extension is used.
- `-r FILE` reads packets from a file.
- `-c COUNT` captures a specific count of packets. By default, you have to press Ctrl+C to stop.

### Name Resolution and Verbosity

- Tcpdump will resolve IP addresses and print friendly domain names. Use `-n` to stop this.
- Port `80` being resolved to `http` can be stopped with `-nn`, which also stops protocol number resolution.
- `-v` produces a slightly more verbose output. Verbosity can be increased with `-vv` and `-vvv`.

Example from the notes:

```shell-session
sudo tcpdump -i ens5 -c 5 -n
```

### Summary

| Command | Explanation |
| --- | --- |
| `tcpdump -i INTERFACE` | Captures packets on a specific network interface |
| `tcpdump -w FILE` | Writes captured packets to a file |
| `tcpdump -r FILE` | Reads captured packets from a file |
| `tcpdump -c COUNT` | Captures a specific number of packets |
| `tcpdump -n` | Do not resolve IP addresses |
| `tcpdump -nn` | Do not resolve IP addresses and do not resolve protocol numbers |
| `tcpdump -v` | Verbose display; verbosity can be increased with `-vv` and `-vvv` |

More examples:

- `tcpdump -i wlo1 -w data.pcap` captures packets by listening on the `wlo1` interface and writes them to `data.pcap`.
- `tcpdump -i any -nn` captures on all interfaces without name resolution.

## Key Takeaways

- Choose the interface with `-i`, save with `-w`, and read back with `-r`.
- Use `-c` for a fixed packet count and `-nn` for clean numeric output.
