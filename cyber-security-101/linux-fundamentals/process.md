# Linux Processes

## Overview

This note covers how to view and manage processes, how systemd manages services, and how to background and foreground processes.

## Key Concepts

### Viewing Processes

- `ps` checks processes.
- `ps aux` shows the processes run by other users.
- `top` shows real-time statistics about the processes running on the system, instead of a one-time view. These statistics refresh every 10 seconds.

### Killing Processes

A process can be killed by its ID, for example:

```bash
kill 1337
```

The signals used are:

- **SIGTERM:** kill the process, but allow it to do some cleanup tasks beforehand.
- **SIGKILL:** kill the process. It does not do any cleanup after the fact.
- **SIGSTOP:** stop or suspend a process.

### Namespaces and systemd

**systemd** is the first process that starts on boot. The `systemctl` command allows interaction with the systemd process or daemon:

```bash
systemctl [option] [service]
```

There are five options with `systemctl`:

- Start
- Stop
- Enable
- Disable
- Status

### Backgrounding and Foregrounding

- `Ctrl + Z` backgrounds the current process.
- `&` is also used to background a process.
- A command such as `echo` runs in the foreground.
- `fg` brings a background process back into focus in the foreground.

## Practical Steps / Commands

```bash
ps aux
top
kill 1337
systemctl [option] [service]
fg
```

## Key Takeaways

- `ps` and `ps aux` list processes. `top` shows them in real time.
- SIGTERM allows cleanup. SIGKILL does not. SIGSTOP suspends a process.
- systemd is the first process on boot, and `systemctl` controls its services.
- `Ctrl + Z` and `&` background a process. `fg` brings it back to the foreground.
