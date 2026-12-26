# Automation with Cron

## Overview

Cron runs commands automatically at scheduled times. The cron process executes each line of the crontab step by step. **Crontab** is one of the processes started during boot. It is responsible for facilitating and managing cron jobs.

A **daemon** is a program that runs in the background to perform a specific task.

## Key Concepts

Each crontab line requires 6 specific values:

| Value | Description |
| --- | --- |
| MIN | What minute to execute at |
| HOUR | What hour to execute at |
| DOM | What day of the month to execute at |
| MON | What month of the year to execute at |
| DOW | What day of the week to execute at |
| CMD | The actual command that will be executed |

For example, this line copies the Documents folder to the backups folder every 12 hours:

```bash
0 */12 * * * cp -R /home/cmnatic/Documents /var/backups/
```

The `*/12` part means **every 12 units**. In the hour field, it means the job runs every 12 hours. The `*` character means no specific value is given, so the job runs for every value of that field.

A generator can help build crontab lines: https://crontab-generator.org/

## Practical Steps / Commands

Edit the crontab:

```bash
crontab -e
```

List the current cron jobs:

```bash
crontab -l
```

## Key Takeaways

- A crontab line has 6 values: minute, hour, day of month, month, day of week, and the command.
- `*` means every value. `*/12` means every 12 units.
- `crontab -e` edits cron jobs and `crontab -l` lists them.
- A daemon is a background program that performs a specific task.
