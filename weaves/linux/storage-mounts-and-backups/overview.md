---
id: f8808153-7e37-565d-80f5-3c817891aa80
slug: overview
title: Storage, mounts, and backups
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/storage-mounts-and-backups
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - block-devices-partitions-and-fs
  - mounting-fstab-and-disk-usage
  - archiving-compression-and-rsync
---

# Storage, mounts, and backups

## The story

Inspect block devices, partitions, filesystems, and LVM layers, attach storage with mount and /etc/fstab, diagnose full blocks and exhausted inodes with df and du, and archive or synchronize files with tar and rsync.

## Vocabulary

```quarry-vocab
- id: block-device
  term: block device
  plain: A storage device file under /dev, such as /dev/nvme0n1 or /dev/sda, that transfers fixed-size data blocks rather than single characters.
- id: filesystem
  term: filesystem
  plain: The on-disk structure (such as ext4 or XFS) formatted onto a partition or logical volume to organize directories, inodes, journals, and data blocks.
- id: lvm
  term: LVM (Logical Volume Manager)
  plain: A storage abstraction layer that pools Physical Volumes into Volume Groups and carves out resizable Logical Volumes beneath filesystems.
- id: mount-point
  term: mount point
  plain: An existing directory in the Linux tree where a formatted block device's root directory is attached with mount or /etc/fstab.
- id: uuid
  term: UUID
  plain: A Universally Unique Identifier stored in a filesystem's metadata that /etc/fstab and mount can reference independently of kernel device names such as /dev/sda1.
```
