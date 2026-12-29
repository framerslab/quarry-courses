---
id: c444628b-1d23-557b-ae79-6566bed8a2d1
slug: mounting-fstab-and-disk-usage
title: Mount drives, fstab, df, and du
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/storage-mounts-and-backups/mounting-fstab-and-disk-usage
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: man-mount
    publisher: Linux man-pages Project (man7.org)
    title: 'mount(8): mount a filesystem'
    url: https://man7.org/linux/man-pages/man8/mount.8.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: man-fstab
    publisher: Linux man-pages Project (man7.org)
    title: 'fstab(5): static information about the filesystems'
    url: https://man7.org/linux/man-pages/man5/fstab.5.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: man-df
    publisher: Linux man-pages Project (man7.org)
    title: 'df(1) and du(1): filesystem disk space and file space usage'
    url: https://man7.org/linux/man-pages/man1/df.1.html
    accessed: "2026-12-09"
    license: Linux man-pages
---

# Mount drives, fstab, df, and du

## In plain words

Linux has no drive letters like `C:` or `D:`; instead, `mount` attaches every formatted filesystem onto an existing directory called a **mount point** inside the single `/` tree, and `/etc/fstab` makes mounts persist across reboots. Once mounted, `df` reports free blocks and **inodes** per filesystem while `du` totals disk usage by directory. [src:man-mount] [src:man-fstab]

Each non-comment line in `/etc/fstab` holds six fields: device identifier (prefer `UUID=...` from `blkid`), mount point, filesystem type, mount options (such as `defaults,noatime`, or `nofail` for optional mounts the host can boot without), dump flag (`0`), and `fsck` pass order (`1` for an ext4 root filesystem `/`, `2` for other local ext4 filesystems checked at boot, `0` to skip such as XFS or network mounts). Referencing `UUID=` identifies a filesystem by its stored metadata identifier rather than by a kernel device name such as `/dev/sda` or `/dev/sdb`, which can change across reboots or hardware changes. [src:man-fstab]

When a server reports `No space left on device`, run both `df -h` (block space per mounted filesystem) and `df -i` (free inodes per filesystem), because millions of tiny cache or queue files can exhaust 100% of a filesystem's inodes while gigabytes of blocks remain free. When blocks are full, locate the largest directories on that filesystem with `du -xh --max-depth=1 /var`; when inodes are exhausted, locate directories holding the most entries with GNU `du --inodes -x --max-depth=1 /var` or by counting files per subdirectory with `find`. [src:man-df] [src:man-mount]

## Picture

```quarry-visual
caption: This chart compares illustrative directory sizes on a sample host. [src:man-df]
alt: A bar chart comparing illustrative directory sizes on a sample host, ranking /var/log largest, followed by /var/lib, /usr, and /home.
drawing:
  kind: vega_lite
  params:
    spec:
      title: Sample Directory Usage (GiB)
      data:
        values:
        - dir: /var/log
          gib: 28
        - dir: /var/lib
          gib: 14
        - dir: /usr
          gib: 6
        - dir: /home
          gib: 4
      mark: bar
      encoding:
        x:
          field: dir
          type: nominal
          sort: null
          title: Directory
        "y":
          field: gib
          type: quantitative
          title: Used Space (GiB)
  alt: A bar chart comparing illustrative directory sizes on a sample host, ranking /var/log largest, followed by /var/lib, /usr, and /home.
```

![A bar chart comparing illustrative directory sizes on a sample host, ranking /var/log largest, followed by /var/lib, /usr, and /home.](./assets/diagrams/mounting-fstab-and-disk-usage-picture-1.svg)

## Why it works

Common causes of `No space left on device` (`ENOSPC`) include full data blocks (`df -h`), exhausted inodes (`df -i`), and unlinked files held open by running processes (`lsof +L1`), which can overlap because an unlinked open file continues holding its data blocks and inode until every process closes it. [src:man-df] Because Linux attaches separate filesystems inside one unified `/` tree, restricting `du` with `-x` prevents directories mounted from other disks from inflating the space totals of the full filesystem you are investigating. [src:man-mount] [src:man-df]

## The rule

Write `/etc/fstab` entries with `UUID=`, reserve `nofail` for optional mounts the host can boot without, validate every `fstab` edit before rebooting (noting that `mount -a` skips `noauto` entries and leaves already-mounted filesystems unchanged), and check both `df -h` and `df -i` on space errors. [src:man-fstab] [src:man-df]

## How to do it

1. List active mounts with `findmnt`, and check block and inode usage with `df -hT` and `df -i`. [src:man-mount] [src:man-df]
2. Mount a volume manually on an empty directory with `sudo mkdir -p /mnt/data && sudo mount UUID=4f2a91c0-1234-4abc-8def-1234567890ab /mnt/data`. [src:man-mount]
3. Append a persistent `UUID=` line to `/etc/fstab` (for example, `UUID=4f2a91c0-1234-4abc-8def-1234567890ab /mnt/data ext4 defaults,nofail 0 2`), run `sudo systemctl daemon-reload` to refresh systemd mount units, unmount the manual mount with `sudo umount /mnt/data`, test with `sudo findmnt --verify && sudo mount -a`, and verify the active mount with `findmnt /mnt/data`. [src:man-fstab]
4. Unmount a filesystem with `sudo umount /mnt/data` (if `target is busy`, find open handles with `lsof +f -- /mnt/data` or exit that working directory). [src:man-mount]
5. Find the largest subdirectories on a single filesystem without crossing mount points using `sudo du -xh --max-depth=1 /var | sort -h`. [src:man-df]

## Worked example

```quarry-example
- id: linux/storage-mounts-and-backups/mounting-fstab-and-disk-usage/verify-fstab-and-triage-disk
  title: Check fstab syntax, inspect blocks and inodes, and find the heaviest directory
  code: |-
    sudo findmnt --verify
    df -h /var
    df -i /var
    sudo du -xh --max-depth=1 /var | sort -h
  stdin: ""
  output: "Success, no errors or warnings detected\nFilesystem           Size  Used Avail Use% Mounted on\n/dev/mapper/vg0-var   50G   42G  8.0G  84% /var\nFilesystem            Inodes  IUsed   IFree IUse% Mounted on\n/dev/mapper/vg0-var  1966080  84210 1881870    5% /var\n4.0K\t/var/opt\n14G\t/var/lib\n28G\t/var/log\n42G\t/var\n"
  text: On this sample host, `findmnt --verify` checks `/etc/fstab`, `df -h` and `df -i` compare block usage (42G of 50G, 84%) with inode usage (5%), and `du -xh --max-depth=1 /var | sort -h` stays inside `/var`'s filesystem, listing `/var/log` (28G) directly above the `/var` total (42G). [src:man-fstab] [src:man-df]
```

## Trace

```quarry-trace
caption: Decode all six whitespace-separated columns of an `/etc/fstab` entry [src:man-fstab]
columns:
- Column
- Example
- Purpose
rows:
- cells:
  - "1. Device"
  - '`UUID=4f2a91c0-1234-4abc-8def-1234567890ab`'
  - Identifies the ext4 filesystem by UUID across reboots
  text: Full filesystem UUIDs stay constant even when cables or cloud disk ordering change `/dev/sdX`. [src:man-fstab]
- cells:
  - "2. Mount point"
  - '`/srv/data`'
  - Directory where the filesystem attaches
  text: The mount-point directory must exist; any pre-existing files inside it become hidden while the filesystem is mounted. [src:man-mount]
- cells:
  - "3 and 4. Type and Options"
  - '`ext4  defaults,nofail`'
  - Filesystem driver and mount flags
  text: Here `ext4` selects the filesystem driver, `defaults` applies the standard mount options, and `nofail` marks `/srv/data` as optional so boot can proceed if that data disk is absent (unlike a required mount without `nofail`). [src:man-fstab]
- cells:
  - "5 and 6. Dump and Pass"
  - '`0  2`'
  - Legacy dump flag and `fsck` boot check order
  text: Here `0` disables legacy `dump` backups, and `2` schedules `/srv/data` for boot-time `fsck` after the root filesystem (`/`). [src:man-fstab]
```

## The trap

A syntax error or missing UUID in `/etc/fstab` without `nofail` can drop a server into **emergency mode** on the next reboot, locking out remote SSH access until the entry is fixed from a local console. Mounting a drive onto a **non-empty** directory also hides the original files underneath until unmounted, making `df` show space used that `du` cannot see. [src:man-fstab] [src:man-mount]

## Quick checks

```quarry-quick
- id: linux/storage-mounts-and-backups/mounting-fstab-and-disk-usage/why-uuid-in-fstab
  q: Why should `/etc/fstab` identify disks by `UUID=` instead of `/dev/sdb1`?
  a: Kernel device names such as `/dev/sdb1` can change if drives are added or reordered, whereas a filesystem's UUID stays fixed.
  why: If an added drive or changed bus order shifts `/dev/sdb1` to `/dev/sdc1` on reboot, a device-name entry mounts the wrong partition or fails boot, whereas `UUID=` (read via `blkid` or `lsblk -f`) still locates the intended filesystem.
  cite: man-fstab
- id: linux/storage-mounts-and-backups/mounting-fstab-and-disk-usage/inode-exhaustion-check
  q: '`df -h` shows 40% free disk space on `/var`, yet creating a new file fails with `No space left on device`. Which command checks whether `/var` has run out of inodes?'
  a: '`df -i /var`, which reports free and used inodes.'
  why: A filesystem filled with millions of tiny files can hit 100% inode exhaustion even while gigabytes of data blocks remain free.
  cite: man-df
- id: linux/storage-mounts-and-backups/mounting-fstab-and-disk-usage/test-fstab-before-reboot
  q: After running `sudo systemctl daemon-reload` for an `/etc/fstab` edit, which two validation commands check syntax and test mounting entries before rebooting?
  a: '`sudo findmnt --verify` and `sudo mount -a`.'
  why: '`findmnt --verify` checks `/etc/fstab` syntax and targets, and `mount -a` attempts to mount unmounted non-`noauto` entries so errors surface before a reboot.'
  cite: man-fstab
```
