# Volume Shadow Copy Service (VSS)

## Overview

**Volume Shadow Copy Service (VSS)** is a Windows feature that creates a snapshot of your files at one specific moment, even if those files are currently being used.

## Key Concepts

When VSS is enabled (System Protection turned on), you can perform the following tasks from within advanced system settings:

- Create a restore point.
- Perform system restore.
- Configure restore settings.
- Delete restore points.

Shadow copies allow users to view the contents of shared folders as the contents existed at previous points in time. In the screenshot, volume `C:\` is selected. Its next run time is disabled, and it has one share.

![Shadow Copies dialog for volume C](../assets/Pasted%20image%2020260731203824.png)

*Figure: The Shadow Copies dialog shows volume `C:\` selected, with options to enable, create, delete, or revert shadow copies.*

### VSS and Ransomware

Many types of ransomware know about VSS. Before encrypting your files, they often run commands to delete all shadow copies. If shadow copies remain, you might restore your files without paying the ransom.

## Key Takeaways

- VSS takes snapshots of files, even while they are in use.
- Restore points let you roll the system back to an earlier state.
- Ransomware often deletes shadow copies first, so victims cannot restore files for free.
