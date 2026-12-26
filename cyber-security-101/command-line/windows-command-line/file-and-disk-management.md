# File and Disk Management Commands

## Overview

Command Prompt commands are used to navigate directories and to create, copy, move, and delete files and folders.

## Key Concepts

### Navigating and Listing

- `cd` without parameters displays the current drive and directory.
- `dir` views the child directories.
- `dir /a` displays hidden and system files as well.
- `dir /s` displays files in the current directory and all subdirectories.
- `tree` visually represents the child directories and subdirectories.

In the screenshot, `tree` shows the folders under `C:\Users\user`: Desktop, Documents, Downloads, Favorites, Links, Music, Pictures, Saved Games, and Videos.

![tree command showing folder structure](../../assets/Pasted%20image%2020260801230256.png)

*Figure: `tree` shows the folder structure under `C:\Users\user`.*

### Creating and Removing Directories

```text
mkdir directory_name
rmdir directory_name
```

### Viewing, Copying, Moving, and Deleting Files

- `type` dumps the contents of a text file on the screen.
- `copy` copies files:

```text
copy <source> <destination>
```

For example, in `copy test.txt test2.txt`, `copy` is the command, `test.txt` is the source file, and `test2.txt` is the destination file that will be created.

- `move` moves files.
- `del` or `erase` deletes a file.
- The `*` character refers to multiple files. For example, `copy *.md C:\Markdown` copies all files with the `md` extension to the directory `C:\Markdown`.

## Practical Steps / Commands

```text
cd                       :: show current drive and directory
dir                      :: list child directories
dir /a                   :: include hidden and system files
dir /s                   :: include all subdirectories
tree                     :: show folders as a tree
mkdir directory_name     :: create a directory
rmdir directory_name     :: remove a directory
type file.txt            :: display a text file
copy <source> <destination>
move <source> <destination>
del file.txt             :: delete a file (erase also works)
copy *.md C:\Markdown    :: copy all .md files using a wildcard
```

## Key Takeaways

- `cd`, `dir`, and `tree` navigate and display the file system.
- `mkdir` and `rmdir` create and remove directories.
- `copy`, `move`, and `del` manage files, and `*` matches multiple files at once.
