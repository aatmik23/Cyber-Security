# Memory Investigation with Volatility

## Objective

Investigate a Windows memory image, `wcry.mem`, with Volatility 3. List processes, command lines, files, and loaded modules. Then extract strings from the image.

## Tools Used

- Volatility 3 Framework 2.0.0 (`vol3`)
- Linux `strings` utility

## What I Did

Analysts often rely on tools such as Volatility when dealing with memory images as evidence. The basic form is `vol3 -f wcry.mem`. Plugins are added to investigate.

1. I ran **PsTree**. This plugin lists processes in a tree based on their parent process ID.

```bash
vol3 -f wcry.mem windows.pstree.PsTree
```

The tree showed System (PID 4), smss.exe, winlogon.exe, services.exe, and svchost.exe.

![PsTree output](../../assets/Pasted%20image%2020260813122843.png)

*Figure: PsTree output showing the process tree from System down to svchost.exe.*

2. I ran **PsList**. This plugin lists all currently active processes in the machine.

```bash
vol3 -f wcry.mem windows.pslist.PsList
```

![PsList output](../../assets/Pasted%20image%2020260813122938.png)

*Figure: PsList output listing active processes with PID, PPID, threads, handles, and create time.*

3. I ran **CmdLine**. This plugin lists process command line arguments.

```bash
vol3 -f wcry.mem windows.cmdline.CmdLine
```

The output showed paths such as `\SystemRoot\System32\smss.exe` and `C:\WINDOWS\system32\svchost.exe -k netsvcs`.

![CmdLine output](../../assets/Pasted%20image%2020260813123007.png)

*Figure: CmdLine output showing the command line arguments for each process.*

4. I ran **FileScan**. This plugin scans for file objects in a Windows memory image. The results have more than 1,400 lines.

```bash
vol3 -f wcry.mem windows.filescan.FileScan
```

The output showed file paths such as `\WINDOWS\system32\security.dll` and `\boot.ini`, each with an offset and size.

![FileScan output](../../assets/Pasted%20image%2020260813123132.png)

*Figure: FileScan output showing file objects with offsets, names, and sizes.*

5. I ran **DllList**. This plugin lists the loaded modules in a Windows memory image.

```bash
vol3 -f wcry.mem windows.dlllist.DllList
```

6. I ran **PsScan**. This plugin scans for processes present in a Windows memory image.

```bash
vol3 -f wcry.mem windows.psscan.PsScan
```

The output included `taskdl.exe`, `taskse.exe`, and several `@WanaDecryptor@` processes. Some had exit times.

![PsScan output](../../assets/Pasted%20image%2020260813123443.png)

*Figure: PsScan output showing taskdl.exe, taskse.exe, and @WanaDecryptor@ processes with create and exit times.*

7. I ran **Malfind**. This plugin lists process memory ranges that potentially contain injected code.

```bash
vol3 -f wcry.mem windows.malfind.Malfind
```

8. I saved the output of all plugins to text files in one loop:

```bash
for plugin in windows.malfind.Malfind windows.psscan.PsScan windows.pstree.PsTree windows.pslist.PsList windows.cmdline.CmdLine windows.filescan.FileScan windows.dlllist.DllList; do vol3 -q -f wcry.mem $plugin > wcry.$plugin.txt; done
```

The `-q` option means quiet mode. It does not show the progress in the terminal.

9. I preprocessed the memory image with the Linux `strings` utility. I extracted ASCII, 16-bit little-endian, and 16-bit big-endian strings:

```bash
strings wcry.mem > wcry.strings.ascii.txt
strings -e l wcry.mem > wcry.strings.unicode_little_endian.txt
strings -e b wcry.mem > wcry.strings.unicode_big_endian.txt
```

## Findings

- PsTree and PsList showed the normal Windows process structure, from System and smss.exe down to svchost.exe processes.
- CmdLine showed the full path and arguments for each process.
- FileScan found more than 1,400 lines of file objects.
- PsScan found processes that were no longer active, including `taskdl.exe`, `taskse.exe`, and `@WanaDecryptor@` processes with exit times.
- Plugin output and strings were saved to text files for further searching.

## What I Learned

- Each Volatility plugin answers a different question: process tree, active processes, command lines, files, DLLs, scanned processes, and injected code.
- PsScan can find processes that PsList does not show, including exited processes.
- Saving plugin output to files makes it easier to search later.
- Strings should be extracted in ASCII and both Unicode encodings.

## Conclusion

Volatility 3 gave a clear view of the memory image. The process, file, and command line evidence was collected and saved. The `@WanaDecryptor@` processes stood out in the PsScan results.
