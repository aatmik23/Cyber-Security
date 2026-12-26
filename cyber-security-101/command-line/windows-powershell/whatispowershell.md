# What Is PowerShell?

## Overview

PowerShell is a powerful tool from Microsoft designed for task automation and configuration management. It combines a command-line interface and a scripting language built on the .NET framework.

PowerShell exists because Command Prompt (CMD) is limited. Microsoft created PowerShell to make system administration and automation much more powerful.

| CMD | PowerShell |
|---|---|
| Basic commands | Advanced administration |
| Works mostly with text | Works with objects (structured data) |
| Limited scripting | Powerful scripting language |
| Basic file operations | Can manage Windows, Active Directory, Registry, Services, Azure, Microsoft 365, and more |

## Key Concepts

### Objects and Cmdlets

In PowerShell, an object represents an item with properties (characteristics) and methods (actions). When a cmdlet (pronounced "command-let") is run in PowerShell, it returns objects that retain their properties and methods.

Cmdlets follow a consistent `Verb-Noun` naming convention. This structure makes it easy to understand what each cmdlet does. The verb describes the action, and the noun specifies the object on which the action is performed. For example:

- `Get-Content` retrieves (gets) the content of a file and displays it in the console.
- `Set-Location` changes (sets) the current working directory.

### Discovering Commands: `Get-Command`

`Get-Command` is an essential tool for discovering what commands one can use. The screenshot shows part of its output, listing cmdlets such as `Get-PSCallStack`, `Get-PSDrive`, and `Get-Random`.

![Get-Command output listing cmdlets](../../assets/Pasted%20image%2020260802013346.png)

*Figure: `Get-Command` lists available commands, including many `Get-*` cmdlets.*

To display only the available commands of type "function", use `-CommandType "Function"`:

```powershell
Get-Command -CommandType "Function"
```

![Get-Command filtered to functions](../../assets/Pasted%20image%2020260802013710.png)

*Figure: `Get-Command -CommandType "Function"` lists only functions, such as `Add-BCDataCacheExtension`.*

### Getting Help: `Get-Help`

`Get-Help` shows help for a cmdlet. In the screenshot, `Get-Help Get-Date` shows the name, synopsis ("Gets the current date and time"), and syntax. Appending `-examples` shows usage examples.

![Get-Help Get-Date showing name, synopsis, and syntax](../../assets/Pasted%20image%2020260802013816.png)

*Figure: `Get-Help Get-Date` shows the cmdlet's synopsis and syntax.*

### Aliases

The cmdlet to list files is:

```powershell
Get-ChildItem
```

PowerShell provides the alias:

```powershell
dir
```

`Get-Alias` lists aliases and the cmdlets they point to. In the screenshot, `%` maps to `ForEach-Object`, `?` maps to `Where-Object`, `cat` maps to `Get-Content`, and `cd` maps to `Set-Location`.

![Get-Alias listing aliases and their cmdlets](../../assets/Pasted%20image%2020260802014110.png)

*Figure: `Get-Alias` shows aliases such as `cat` for `Get-Content` and `cd` for `Set-Location`.*

### Finding and Installing Modules

Search for a module:

```powershell
Find-Module -Name "PowerShell*"
```

Download and install a module:

```powershell
Install-Module -Name "PowerShellGet"
```

## Practical Steps / Commands

```powershell
Get-Command
Get-Command -CommandType "Function"
Get-Help Get-Date
Get-Help Get-Date -examples
Get-Alias
Find-Module -Name "PowerShell*"
Install-Module -Name "PowerShellGet"
```

## Key Takeaways

- PowerShell works with objects, not just text, which makes it far more powerful than CMD.
- Cmdlets follow a `Verb-Noun` naming convention.
- `Get-Command`, `Get-Help`, and `Get-Alias` help you discover and learn commands.
- Modules can be found with `Find-Module` and installed with `Install-Module`.
