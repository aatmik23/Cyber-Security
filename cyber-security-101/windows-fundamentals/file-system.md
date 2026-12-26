# Windows File System (NTFS)

## Overview

The Windows file system is the **New Technology File System**, or simply **NTFS**. Before NTFS, there was **FAT16/FAT32** (File Allocation Table) and **HPFS** (High Performance File System).

## Key Concepts

NTFS automatically repairs folders and files on disk using information stored in a log file. Its features include:

- Support for files larger than 4 GB.
- Specific permissions on folders and files.
- Folder and file compression.
- Encrypting File System (EFS).

### NTFS Permissions

The permissions are **Full control**, **Modify**, **Read & Execute**, **List folder contents**, **Read**, and **Write**. Their meaning differs for folders and files:

| Permission | Meaning for Folders | Meaning for Files |
|---|---|---|
| Read | Permits viewing and listing of files and subfolders | Permits viewing or accessing the file's contents |
| Write | Permits adding of files and subfolders | Permits writing to a file |
| Read & Execute | Permits viewing and listing of files and subfolders, and executing files; inherited by files and folders | Permits viewing and accessing the file's contents, and executing the file |
| List Folder Contents | Permits viewing and listing of files and subfolders, and executing files; inherited by folders only | N/A |
| Modify | Permits reading and writing of files and subfolders; allows deletion of the folder | Permits reading and writing of the file; allows deletion of the file |
| Full Control | Permits reading, writing, changing, and deleting of files and subfolders | Permits reading, writing, changing, and deleting of the file |

![Table of NTFS permissions for folders and files](../assets/Pasted%20image%2020260731123744.png)

*Figure: NTFS permissions and what each one means for folders and for files.*

Permissions are set on the **Security** tab of a folder or drive. In the screenshot, the `Users` group on `C:\` is allowed **Read & execute**, **List folder contents**, and **Read**. The other groups and users listed are `CREATOR OWNER`, `SYSTEM`, and `Administrators`.

![Security tab showing permissions for the Users group on C drive](../assets/Pasted%20image%2020260731123805.png)

*Figure: The Security tab for `C:\` shows the Users group allowed Read & execute, List folder contents, and Read.*

### Alternate Data Streams (ADS)

Another feature of NTFS is **Alternate Data Streams (ADS)**. A normal file has one default stream:

```text
message.txt
        |
        v
Default Stream
This is Linux.
```

With ADS, the same file also carries a hidden alternate stream:

```text
message.txt
        |
        +------------> Default Stream
        |              This is Linux.
        |
        +------------> Alternate Stream
                       Secret Password
```

Malware writers have used ADS to hide data.

## Key Takeaways

- NTFS replaced FAT16/FAT32 and HPFS as the Windows file system.
- NTFS supports large files, permissions, compression, and EFS encryption.
- Permissions control what users and groups can do with files and folders.
- ADS can hide extra data inside a file, and malware has used it for that purpose.
