# Navigating the File System in PowerShell

## Overview

PowerShell cmdlets navigate and manage the file system. Familiar aliases such as `dir` and `cd` still work, but they map to PowerShell cmdlets.

## Key Concepts

### Listing Items: `Get-ChildItem`

`dir` is an alias for `Get-ChildItem`. In the screenshot, `Get-ChildItem -Path C:\Windows\` lists the folders inside `C:\Windows`, such as ADFS, AppCompat, and assembly, with their mode and last write time.

![Get-ChildItem listing folders in C:\Windows](../../assets/Pasted%20image%2020260802015142.png)

*Figure: `Get-ChildItem -Path C:\Windows\` lists the contents of the Windows folder.*

### Changing Location: `Set-Location`

`cd` is an alias for `Set-Location`. The screenshot shows moving into `.\Documents\`, back with `cd ..`, and into Documents again with `Set-Location .\Documents\`.

![cd and Set-Location changing directories](../../assets/Pasted%20image%2020260802015338.png)

*Figure: `cd` and `Set-Location` both change the current directory.*

### Creating Items: `New-Item`

`New-Item` creates files and directories. The screenshot creates a directory named `newitem` inside Documents:

```powershell
New-Item .\Documents\newitem -ItemType "Directory"
```

![New-Item creating a directory named newitem](../../assets/Pasted%20image%2020260802015729.png)

*Figure: `New-Item .\Documents\newitem -ItemType "Directory"` creates the newitem directory.*

### Removing, Copying, and Moving Items

- `Remove-Item` removes files and directories.
- `Copy-Item` copies items (equivalent to `copy`).
- `Move-Item` moves items (equivalent to `move`).

For example, copying a file and then listing the folder:

```powershell
Copy-Item -Path .\captain-cabin\captain-hat.txt -Destination .\captain-cabin\captain-hat2.txt
PS C:\Users\captain\Documents> Get-ChildItem -Path ".\captain-cabin\"

    Directory: C:\Users\captain\Documents\captain-cabin

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----          9/4/2024  12:50 PM                captain-wardrobe
-a----          9/4/2024  12:50 PM              0 captain-boots.txt
-a----          9/4/2024  12:14 PM            264 captain-hat.txt
-a----          9/4/2024  12:14 PM            264 captain-hat2.txt
-a----          9/4/2024  12:37 PM           2116 ship-flag.txt
```

### Reading Files: `Get-Content`

`Get-Content` displays the contents of a file:

```powershell
Get-Content -Path ".\captain-hat.txt"
```

In the screenshot, `Get-Content .\captain-hat.txt` shows ASCII art of a hat and the text "Don't touch my hat!".

![Get-Content showing the contents of captain-hat.txt](../../assets/Pasted%20image%2020260802015952.png)

*Figure: `Get-Content .\captain-hat.txt` displays the file contents, ending with "Don't touch my hat!".*

## Practical Steps / Commands

```powershell
Get-ChildItem -Path C:\Windows\   # list items (alias: dir)
Set-Location .\Documents\         # change directory (alias: cd)
New-Item .\Documents\newitem -ItemType "Directory"
Remove-Item <path>                # remove an item
Copy-Item -Path <source> -Destination <destination>
Move-Item -Path <source> -Destination <destination>
Get-Content -Path ".\captain-hat.txt"
```

## Key Takeaways

- `dir` maps to `Get-ChildItem` and `cd` maps to `Set-Location`.
- `New-Item`, `Remove-Item`, `Copy-Item`, and `Move-Item` manage files and folders.
- `Get-Content` reads and displays a file.
