---
id: "86a0782d-a453-5ba4-ba96-a713765c3635"
slug: journalctl-cron-and-timers
title: Logs with journalctl, cron, timers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/processes-services-and-packages/journalctl-cron-and-timers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: man-journalctl
    publisher: systemd Project (freedesktop.org)
    title: 'journalctl(1): Print log entries from the systemd journal'
    url: https://www.freedesktop.org/software/systemd/man/latest/journalctl.html
    accessed: "2026-12-09"
    license: LGPL-2.1+
  - id: man-crontab
    publisher: Linux man-pages / Vixie Cron
    title: 'crontab(5): tables for driving cron'
    url: https://man7.org/linux/man-pages/man5/crontab.5.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: systemd-timer
    publisher: systemd Project (freedesktop.org)
    title: 'systemd.timer(5): Timer unit configuration'
    url: https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html
    accessed: "2026-12-09"
    license: LGPL-2.1+
---

# Logs with journalctl, cron, timers

## In plain words

Linux systems using `systemd` record structured kernel and service logs in `systemd-journald` (queried with `journalctl`) and schedule recurring tasks with **cron** (`crontab`) or **`systemd` timers**. [src:man-journalctl] [src:man-crontab]

`journalctl` filters indexed log records by service (`-u nginx`), priority (`-p err`, which shows `err`, `crit`, `alert`, and `emerg`), time window (`--since '1 hour ago'`), live stream (`-f`), and boot (`-b` for current boot, `-b -1` for the previous boot, provided the previous boot's journal was retained via persistent storage such as `/var/log/journal` rather than volatile RAM-only storage). Plain-text logs under `/var/log` are rotated and compressed on a schedule by `logrotate`, and `journald` configures persistence (`Storage=`) and caps storage (`SystemMaxUse=`) in `/etc/systemd/journald.conf`. [src:man-journalctl]

Classic **cron** (`crontab -e`) uses five time fields (minute, hour, day of month, month, and day of week, where common Linux implementations accept both `0` and `7` for Sunday) followed by a command, such as `15 2 * * *` for 02:15 daily; if the host is powered off across a scheduled time, classic `cron` skips the missed run and waits for the next matching schedule. A **`systemd` `.timer` unit** pairs a calendar schedule (`OnCalendar=daily` or `OnCalendar=*-*-* 02:15:00`) with a matching `.service` unit, sends service output to `systemd-journald` (queried with `journalctl`), supports `RandomizedDelaySec=` for jitter, and with `Persistent=true` records the last trigger timestamp and triggers a single catch-up activation when the timer next activates after one or more missed triggers during downtime. [src:man-crontab] [src:systemd-timer]

## Picture

```quarry-visual
caption: 'Five cron fields set the schedule before the command: minute (0-59), hour (0-23), day of month (1-31), month (1-12), and weekday (0-6 or 7 for Sunday). [src:man-crontab]'
alt: 'Four connected schedule tiles: 1. Min & Hour (0-59 / 0-23), 2. Day & Month (1-31 / 1-12), 3. Weekday (0-6 or 7 for Sunday), 4. Action (Shell command). [src:man-crontab]'
drawing:
  kind: stage_tiles
  params:
    stages:
    - - "1. Min & Hour"
      - "0-59 / 0-23"
    - - "2. Day & Month"
      - "1-31 / 1-12"
    - - "3. Weekday"
      - "0-6 or 7 (Sun)"
    - - "4. Action"
      - Shell command
  alt: 'Four-tile cron syntax diagram: minute/hour (0-59, 0-23), day/month (1-31, 1-12), weekday (0-6 or 7 for Sunday), and shell command. [src:man-crontab]'
```

![Four-tile cron syntax diagram: minute/hour (0-59, 0-23), day/month (1-31, 1-12), weekday (0-6 or 7 for Sunday), and shell command.](./assets/diagrams/journalctl-cron-and-timers-picture-1.svg)

## Why it works

`journalctl` indexes log entries by unit, priority, boot, and timestamp: `journalctl -u app -p warning --since '15 min ago'` returns only entries from `app` at priority `warning` or higher recorded within the past 15 minutes. [src:man-journalctl] Pairing a `systemd` `.timer` with a `.service` unit also applies standard `systemd` unit controls (such as per-unit resource settings, `User=`, and `After=` ordering) to each scheduled run. [src:systemd-timer]

## The rule

Query logs with targeted `journalctl` filters (`-u`, `-p`, `-b`, `--since`), set `PATH` or specify full executable paths in `crontab` for tools outside cron's minimal `PATH`, and use a `systemd` calendar timer with `OnCalendar=` and `Persistent=true` when missed runs should trigger a single catch-up activation after downtime. [src:man-journalctl] [src:man-crontab] [src:systemd-timer]

## How to do it

1. Tail live logs for one unit with `journalctl -u nginx -f` or inspect the last 50 lines with `journalctl -u nginx -n 50 --no-pager`. [src:man-journalctl]
2. Investigate a sudden reboot by reading errors from the previous boot with `journalctl -b -1 -p err` (requires retained persistent journals). [src:man-journalctl]
3. Check how much disk space the journal uses with `journalctl --disk-usage` and set a storage cap in `/etc/systemd/journald.conf` (`SystemMaxUse=500M`). [src:man-journalctl]
4. Edit your user schedule with `crontab -e` and list active entries with `crontab -l`; declare `PATH=/usr/local/bin:/usr/bin:/bin` at the top of the file or invoke tools by absolute path such as `/usr/local/bin/backup.sh`. [src:man-crontab]
5. Inspect active `systemd` timers and their previous/next trigger times with `systemctl list-timers` (add `--all` to include inactive timers as well). [src:systemd-timer]

## Worked example

```quarry-example
- id: linux/processes-services-and-packages/journalctl-cron-and-timers/query-journal-and-timers
  title: Inspect recent service warnings in journalctl and list active timers
  code: |-
    journalctl -u backup.service --since "2026-12-09 00:00" -p warning --no-pager
    systemctl list-timers backup.timer --no-pager
  stdin: ""
  output: |
    Dec 09 02:15:04 host1 backup[3112]: WARN destination /mnt/backup at 88% capacity
    NEXT                        LEFT        LAST                        PASSED     UNIT         ACTIVATES
    Thu 2026-12-10 02:15:00 UTC 15h left    Wed 2026-12-09 02:15:01 UTC 8h ago     backup.timer backup.service

    1 timers listed.
    Pass --all to see loaded but inactive timers, too.
  text: On this host, `journalctl -u backup.service --since "2026-12-09 00:00" -p warning --no-pager` selects `backup.service` entries at warning priority or higher since the specified midnight, while `systemctl list-timers backup.timer --no-pager` lists the timer's previous trigger (`LAST`) and next scheduled trigger (`NEXT`). [src:man-journalctl] [src:systemd-timer]
```

## Trace

```quarry-trace
caption: Decode common five-field `crontab` schedules [src:man-crontab]
columns:
- Cron expression
- Schedule
- Notes
rows:
- cells:
  - '`*/15 * * * *`'
  - Every 15 minutes
  - Runs at minutes 0, 15, 30, and 45
  text: In cron syntax, `*` spans the full allowed range of a field and `/N` selects every `N`th value starting from the range's lower bound (for example, `*/2` in the hour field runs at even hours). [src:man-crontab]
- cells:
  - '`30 3 * * 0`'
  - Sundays at 03:30
  - Both `0` and `7` represent Sunday in common Linux cron implementations [src:man-crontab]
  text: 'Read the five fields left to right: minute `30`, hour `3`, any day of month (`*`), any month (`*`), and weekday `0` (Sunday). [src:man-crontab]'
- cells:
  - '`0 9 * * 1-5`'
  - Weekdays at 09:00
  - Monday (`1`) through Friday (`5`) [src:man-crontab]
  text: Ranges (`1-5`) match consecutive values and comma lists (`1,3,5`) match discrete values. [src:man-crontab]
- cells:
  - '`0 2 1 * *`'
  - "1st of each month at 02:00"
  - Avoid setting both day-of-month and weekday unless logical OR is intended
  text: When both day-of-month and weekday are restricted, cron runs when **either** matches (logical OR). [src:man-crontab]
```

## The trap

Two `cron` behaviors frequently break scheduled commands that ran interactively. First, `cron` runs with a **minimal `PATH`** (often `/usr/bin:/bin`), so executables in `/usr/local/bin` fail with `command not found` unless you set `PATH` in the crontab or use an explicit path. Second, `cron` ends the shell command at the first unescaped **`%`** in a `crontab` line, such as `date +%F`, translating `%` into a **newline** and passing the remainder to standard input. Escape it as `date +\%F` or move the command into a script file. [src:man-crontab]

## Quick checks

```quarry-quick
- id: linux/processes-services-and-packages/journalctl-cron-and-timers/previous-boot-logs
  q: After a crash and reboot, an operator runs `journalctl -b -p err` and sees only messages from the new startup. Why were the crash logs missing, which command reads error-and-higher entries from the boot immediately before the current one, and which priorities does `-p err` include?
  a: '`-b` without an offset queries only the current boot. Run `journalctl -b -1 -p err` (when persistent journaling is enabled) to read the previous boot; `-p err` includes `err`, `crit`, `alert`, and `emerg`.'
  why: If `journalctl -b -1 -p err` returns no prior-boot entries, inspect `Storage=` in `/etc/systemd/journald.conf` and check whether `/var/log/journal` exists to confirm persistent storage was active before the crash.
  cite: man-journalctl
- id: linux/processes-services-and-packages/journalctl-cron-and-timers/cron-percent-trap
  q: Why does `0 2 * * * /usr/bin/tar -czf /backup/$(date +%F).tar.gz /etc` fail inside `crontab`?
  a: '`cron` ends the shell command at the first unescaped `%` (treating the remainder as standard input), so the shell sees an unfinished `$(date +` substitution; escape it as `+\%F` or move the command into a script.'
  why: Because interactive Bash treats `%` inside `date +%F` as an ordinary argument character, testing the command in a terminal does not expose this crontab parsing failure; moving the command into an executable script bypasses crontab `%` translation altogether.
  cite: man-crontab
- id: linux/processes-services-and-packages/journalctl-cron-and-timers/timer-persistent
  q: A server scheduled for a daily 02:15 backup is powered off for three days. How do a classic `crontab` entry (`15 2 * * *`) and a `systemd` `OnCalendar=*-*-* 02:15:00` timer with `Persistent=true` behave differently when the host powers back on?
  a: Classic `cron` skips the missed runs and waits until the next 02:15 schedule, whereas the `systemd` timer with `Persistent=true` performs a single catch-up activation when it next activates (not three separate runs, and subject to settings such as `RandomizedDelaySec=`).
  why: After powering the host back on, verify the catch-up run by checking `LAST` and `NEXT` in `systemctl list-timers` and inspecting the paired `.service` output in `journalctl -u backup.service`.
  cite: systemd-timer
```
