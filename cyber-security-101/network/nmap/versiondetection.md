# Nmap Service and Version Detection

## Objective

To detect the operating system and service versions on a target, and to force a scan when a host appears to be down.

## Tools Used

- Nmap

## What I Did

1. Noted the OS detection option, `-O`.
2. Ran a version detection scan against port 8008 on the target:

![Terminal showing the Nmap version detection command](../../assets/Pasted%20image%2020260805142655.png)

*Figure: Running `nmap -sV 10.48.177.1 -p 8008` for service version detection.*

3. Noted how to force the scan. In a `-sS` scan, the target sometimes does not reply, and Nmap will mark the host as down. Adding `-Pn` treats all hosts as online, so hosts that appear to be down are still scanned.

## Findings

| Option | Explanation |
| --- | --- |
| `-O` | OS detection |
| `-sV` | Service and version detection |
| `-A` | OS detection, version detection, and other additions |
| `-Pn` | Scan hosts that appear to be down |

- `-sV` enables version detection.
- `-A` enables both OS and version detection, with other additions.

## What I Learned

- Knowing the service version is more useful than knowing only that a port is open.
- `-Pn` stops Nmap from skipping a host just because it did not answer host discovery.

## Conclusion

Version detection with `-sV`, OS detection with `-O`, or both with `-A` identify what is running on the target. `-Pn` forces the scan when a host looks down.
