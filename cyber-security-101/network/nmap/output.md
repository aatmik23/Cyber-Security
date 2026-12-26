# Nmap Output Options

## Overview

Nmap can show more detail while a scan runs, and it can save the scan report to a file in several formats.

## Key Concepts

### Verbosity and Debugging

- `-v` shows more updates about what is happening.
- Use `-vv` or even `-vvvv` for more verbosity.
- `-d` gives debugging-level output.
- `-d9` gives the highest debugging level noted here.

### Saving the Scan Report

- `-oN <filename>` — Normal output
- `-oX <filename>` — XML output
- `-oG <filename>` — `grep`-able output, useful for `grep` and `awk`
- `-oA <basename>` — Output in all major formats

## Key Takeaways

- Add `-v` for progress updates and `-d` for debugging output.
- Save results with `-oN`, `-oX`, `-oG`, or `-oA` for all major formats at once.
