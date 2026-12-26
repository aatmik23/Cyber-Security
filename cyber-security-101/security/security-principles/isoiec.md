# ISO/IEC 19249 Design Principles

## Overview

The International Organization for Standardization (ISO) and the International Electrotechnical Commission (IEC) have created ISO/IEC 19249. This note covers its architectural principles — domain separation, layering, encapsulation, redundancy, and virtualization — and its five design principles.

## Key Concepts

### 1. Domain Separation

**Meaning:** separate things into different security areas (domains) and give each area its own permissions.

Example in a CPU:

```text
Ring 0 → OS Kernel → HIGH privilege
Ring 3 → User applications → LOW privilege
```

A normal application running in **Ring 3** should not be able to directly perform privileged kernel operations.

**Easy idea:** keep different things in separate security zones.

### 2. Layering

**Meaning:** divide a system into multiple layers, where each layer has a specific job.

For example, the OSI model:

```text
Application
Presentation
Session
Transport
Network
Data Link
Physical
```

Each layer interacts mainly with the layer next to it. In security, this helps because security controls can be applied at multiple layers. This is related to **defence in depth**:

```text
Firewall
   ↓
Authentication
   ↓
Application security
   ↓
Database permissions
   ↓
Encryption
```

If one security layer fails, another may still protect you.

**Easy idea:** do not depend on one security layer. Use multiple layers.

### 3. Encapsulation

**Meaning:** hide the internal details of something and allow access through controlled methods or interfaces.

Example:

```text
Clock
 ├── seconds  ← hidden
 └── increment() ← allowed method
```

Instead of letting a program directly change the value:

```text
seconds = -500
```

it uses the controlled method:

```text
increment()
```

The function can make sure the value stays valid. In cybersecurity, APIs work similarly:

```text
Application
     ↓
   API
     ↓
 Database
```

The application does not directly manipulate the database's internal mechanisms.

**Easy idea:** hide the inside; provide a controlled way to interact with it.

### 4. Redundancy

**Meaning:** have a backup so that if one component fails, another can continue working.

Example:

```text
Server
 ├── Power Supply 1 ✅
 └── Power Supply 2 ✅
```

If Power Supply 1 fails, Power Supply 2 keeps the server running. RAID can also provide redundancy.

This mainly helps with:

- **Availability:** the system stays operational.
- **Integrity:** some systems can detect corrupted or changed data.

**Easy idea:** have backups or replacements so one failure does not bring everything down.

### 5. Virtualization

**Meaning:** use software to create separate virtual environments on the same physical hardware.

For example:

```text
Physical computer
       ↓
   Hypervisor
   /        \
 VM 1       VM 2
Linux      Windows
```

The VMs are separated from each other. In malware analysis, a virtual machine can be used as a sandbox:

```text
Your real computer
       ↓
   Virtual Machine
       ↓
   Malware sample
```

If the malware executes inside the VM, the VM provides an additional security boundary between the malware and the main system.

### Five Design Principles

ISO/IEC 19249 also teaches five design principles:

**Least Privilege:** if a user needs to be able to view a document, give them read rights without write rights.

**Attack Surface Minimisation:** vulnerabilities represent risks that we should aim to minimise.

**Centralized Parameter Validation:** user input can lead to denial of service or remote execution. Considering the number of parameters a system handles, validation of the parameters should be centralized within one library or system.

**Centralized General Security Services:** for example, create a centralized server for authentication. Proper measures should be taken to ensure availability and prevent creating a single point of failure.

**Preparing for Error and Exception Handling:** systems should be prepared for errors and exceptions.

## Key Takeaways

- Domain separation keeps different things in separate security zones.
- Layering applies security controls at multiple layers, so one failure does not remove all protection.
- Encapsulation hides internal details behind controlled interfaces.
- Redundancy keeps a system running when a component fails.
- Virtualization separates environments on the same hardware and can sandbox malware.
- Least privilege, attack surface minimisation, and centralized validation and security services guide secure design.
