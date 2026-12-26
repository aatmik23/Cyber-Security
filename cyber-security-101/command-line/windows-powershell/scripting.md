# PowerShell Scripting

## Overview

Scripting is the process of writing and executing a series of commands contained in a text file.

## Key Concepts

### Who Uses Scripts

For blue team professionals, such as incident responders, malware analysts, and threat hunters, scripts can automate many tasks. These include log analysis, detecting anomalies, and extracting indicators of compromise (IOCs). Scripts can also be used to reverse-engineer malicious code (malware) or automate scanning systems for signs of intrusion.

For the red team, including penetration testers and ethical hackers, scripts can automate tasks like system enumeration, executing remote commands, and crafting obfuscated scripts to bypass defences. PowerShell's deep integration with all types of systems makes it a powerful tool for simulating attacks and testing systems' resilience against real-world threats.

System administrators benefit from scripting for automating checks, managing system configurations, and securing networks, especially in remote or large-scale environments. Scripts can be designed to enforce security policies, monitor system health, and respond automatically to security incidents, enhancing the overall security posture.

### `Invoke-Command`

`Invoke-Command` is essential for executing commands on remote systems. It is fundamental for system administrators, security engineers, and penetration testers. It allows efficient remote management and, combined with scripting, automation of tasks across multiple machines. It can also execute payloads or commands on target systems.

The help examples show two uses:

```powershell
PS C:\Users\captain> Get-Help Invoke-Command -examples

NAME
    Invoke-Command

SYNOPSIS
    Runs commands on local and remote computers.

    ------------- Example 1: Run a script on a server -------------

    Invoke-Command -FilePath c:\scripts\test.ps1 -ComputerName Server01

    The FilePath parameter specifies a script that is located on the local computer. The script runs on the remote computer and the results are returned to the local computer.

    --------- Example 2: Run a command on a remote server ---------

    Invoke-Command -ComputerName Server01 -Credential Domain01\User01 -ScriptBlock { Get-Culture }

    The ComputerName parameter specifies the name of the remote computer. The Credential parameter is used to run the command in the security context of Domain01\User01, a user who has permission to run commands. The ScriptBlock parameter specifies the command to be run on the remote computer.

    In response, PowerShell requests the password and an authentication method for the User01 account. It then runs the command on the Server01 computer and returns the result.
[...]
```

Running a local script on a remote computer:

```powershell
Invoke-Command -FilePath c:\scripts\test.ps1 -ComputerName Server01
```

- `Invoke-Command` runs a command or script.
- `-FilePath c:\scripts\test.ps1` specifies a PowerShell script on your local computer.
- `-ComputerName Server01` tells PowerShell to execute that script on the remote computer named Server01.

Running a command with specific credentials:

```powershell
Invoke-Command -ComputerName Server01 -Credential Domain01\User01 -ScriptBlock { Get-Culture }
```

- `-ComputerName Server01` is the target computer.
- `-Credential Domain01\User01` logs in as `Domain01\User01`.
- `-ScriptBlock { Get-Culture }` is the command to execute remotely.

In this example, the computer is Server01, the domain is Domain01, and the username is User01.

### Scenario: Same Domain, Different Account Needed

Suppose you are logged in as:

```text
THM\Bob
```

But only:

```text
THM\Admin
```

has permission on `RoyalFortune`. Then you must use:

```powershell
Invoke-Command -ComputerName RoyalFortune -Credential THM\Admin -ScriptBlock { Get-Service }
```

Even though both computers are in the same domain, your current account does not have permission.

## Practical Steps / Commands

```powershell
Get-Help Invoke-Command -examples
Invoke-Command -FilePath c:\scripts\test.ps1 -ComputerName Server01
Invoke-Command -ComputerName Server01 -Credential Domain01\User01 -ScriptBlock { Get-Culture }
Invoke-Command -ComputerName RoyalFortune -Credential THM\Admin -ScriptBlock { Get-Service }
```

## Key Takeaways

- Scripts automate tasks for blue teams, red teams, and system administrators.
- `Invoke-Command` runs commands and scripts on remote computers.
- `-Credential` runs the command as a different account when your own account lacks permission.
