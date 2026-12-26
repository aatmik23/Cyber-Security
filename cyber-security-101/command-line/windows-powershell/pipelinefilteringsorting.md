# Pipelines, Filtering, and Sorting in PowerShell

## Overview

The pipeline, shown by the `|` symbol, passes the output of one cmdlet to the next. This makes it possible to sort, filter, and select properties from objects.

## Key Concepts

### Sorting with `Sort-Object`

This command lists items and sorts them by size:

```powershell
Get-ChildItem | Sort-Object Length
```

Common file properties include:

- `Name`: file name.
- `FullName`: full path.
- `Length`: file size (in bytes).
- `Extension`: file extension.
- `CreationTime`: when the file was created.
- `LastWriteTime`: when the file was last modified.

### Filtering with `Where-Object`

`Where-Object` filters objects by a property. In the screenshot, this command lists only `.txt` files in the captain-cabin folder: `captain-boots.txt`, `captain-hat.txt`, and `ship-flag.txt`.

```powershell
Get-ChildItem | Where-Object -Property extension -eq ".txt"
```

![Where-Object filtering for .txt files](../../assets/Pasted%20image%2020260802020849.png)

*Figure: `Where-Object -Property extension -eq ".txt"` lists only the text files.*

Comparison operators used for filtering:

- `-ne`: "not equal". Excludes objects from the results based on the specified criteria.
- `-gt`: "greater than". Filters only objects which exceed a specified value. This is a strict comparison, so objects equal to the value are excluded.
- `-ge`: "greater than or equal to". The non-strict version of `-gt`; a combination of `-gt` and `-eq`.
- `-lt`: "less than". A strict operator that includes only objects strictly below a specified value.
- `-le`: "less than or equal to". The non-strict version of `-lt`; a combination of `-lt` and `-eq`.
- `-like`: matches a pattern with wildcards.

In the screenshot, `-like ship*` matches only `ship-flag.txt`:

```powershell
Get-ChildItem | Where-Object -Property name -like ship*
```

![Where-Object with -like matching ship-flag.txt](../../assets/Pasted%20image%2020260802021046.png)

*Figure: `Where-Object -Property name -like ship*` matches only `ship-flag.txt`.*

### Selecting Properties with `Select-Object`

`Select-Object` chooses which properties to display. In the screenshot, only the name and length of each file are shown:

```powershell
Get-ChildItem | Select-Object name,Length
```

![Select-Object showing name and Length of files](../../assets/Pasted%20image%2020260802021148.png)

*Figure: `Select-Object name,Length` shows only the name and size of each file.*

## Practical Steps / Commands

```powershell
Get-ChildItem | Sort-Object Length
Get-ChildItem | Where-Object -Property extension -eq ".txt"
Get-ChildItem | Where-Object -Property name -like ship*
Get-ChildItem | Select-Object name,Length
```

## Key Takeaways

- The `|` pipeline passes objects from one cmdlet to the next.
- `Sort-Object` sorts, `Where-Object` filters, and `Select-Object` picks properties.
- Operators such as `-eq`, `-ne`, `-gt`, `-lt`, and `-like` control filtering.
