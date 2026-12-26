# FlareVM: Arsenal of Tools

## Overview

**FlareVM** stands for "**Forensics, Logic Analysis, and Reverse Engineering**". It comes with many tools for malware analysis. This note groups the tools by category.

## Key Concepts

### Reverse Engineering and Debugging

- **Ghidra** — NSA-developed open-source reverse engineering suite.
- **x64dbg** — Open-source debugger for binaries in x64 and x32 formats.
- **OllyDbg** — Debugger for reverse engineering at the assembly level.
- **Radare2** — A sophisticated open-source platform for reverse engineering.
- **Binary Ninja** — A tool for disassembling and decompiling binaries.
- **PEiD** — Packer, cryptor, and compiler detection tool.

### Disassemblers and Decompilers

Disassemblers and decompilers are crucial tools in malware analysis. They help analysts understand malicious software's behaviour, logic, and control flow. They break the code into a more understandable format.

- **CFF Explorer** — A PE editor designed to analyse and edit Portable Executable (PE) files.
- **Hopper Disassembler** — A debugger, disassembler, and decompiler.
- **RetDec** — Open-source decompiler for machine code.

### Static and Dynamic Analysis

- **Process Hacker** — Sophisticated memory editor and process watcher.
- **PEview** — A Portable Executable (PE) file viewer for analysis.
- **Dependency Walker** — A tool for displaying an executable's dependencies.
- **DIE (Detect It Easy)** — A packer, compiler, and cryptor detection tool.

### Forensics and Incident Response

- **Volatility** — RAM dump analysis framework for memory forensics.
- **Rekall** — Framework for memory forensics in incident response.
- **FTK Imager** — Disc image acquisition and analysis tool for forensic use.

### Network Analysis

- **Wireshark** — Network protocol analyser for traffic recording and examination.
- **Nmap** — A vulnerability detection and network mapping tool.
- **Netcat** — Read and write data across network connections.

### File Analysis

File analysis is a technique used to examine files for potential security threats. It also helps ensure proper file permissions.

- **FileInsight** — A program for looking through and editing binary files.
- **Hex Fiend** — Hex editor that is light and quick.
- **HxD** — Binary file viewing and editing with a hex editor.

### Scripting and Automation

Scripting and automation involve using scripts, such as Python, to automate repetitive tasks and processes. This makes them more efficient and less prone to human error.

- **Python** — Mainly automation-focused Python modules and tools.
- **PowerShell Empire** — Framework for PowerShell post-exploitation.

### Sysinternals Suite

The Sysinternals Suite is a collection of advanced system utilities. It helps IT professionals and developers manage, troubleshoot, and diagnose Windows systems.

- **Autoruns** — Shows what executables are configured to run during system boot-up.
- **Process Explorer** — Provides information about running processes.
- **Process Monitor** — Monitors and logs real-time process and thread activity.

## Key Takeaways

- FlareVM groups tools by task: reverse engineering, debugging, forensics, network analysis, and file analysis.
- Pick the tool by the question you are asking about the sample.
