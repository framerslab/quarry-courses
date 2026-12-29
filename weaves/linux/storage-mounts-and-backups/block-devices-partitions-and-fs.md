---
id: "23cfa0cb-aac9-5cdb-b222-ba3638e50da6"
slug: block-devices-partitions-and-fs
title: Block devices, partitions, ext4/XFS
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/storage-mounts-and-backups/block-devices-partitions-and-fs
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: man-lsblk
    publisher: Linux man-pages Project (man7.org)
    title: 'lsblk(8): list block devices'
    url: https://man7.org/linux/man-pages/man8/lsblk.8.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: debian-storage
    publisher: Raphael Hertzog & Roland Mas / Debian Project
    title: 'The Debian Administrator''s Handbook: Storage and Filesystems'
    url: https://www.debian.org/doc/manuals/debian-handbook/
    accessed: "2026-12-09"
    license: GPLv2+ / CC BY-SA 3.0
  - id: arch-lvm
    publisher: Arch Linux Project
    title: 'ArchWiki: LVM (Logical Volume Manager)'
    url: https://wiki.archlinux.org/title/LVM
    accessed: "2026-12-09"
    license: GFDL 1.3
---

# Block devices, partitions, ext4/XFS

## In plain words

Linux exposes disks and SSDs as **block devices** under `/dev` (such as `/dev/sda` for SATA/SCSI or `/dev/nvme0n1` for NVMe), slices them into **partitions** using a GPT or MBR partition table, optionally pools them with **LVM**, and formats each volume with a **filesystem** such as `ext4` or `XFS` so files persist on disk across reboots. [src:man-lsblk] [src:debian-storage]

Before touching any disk, inspect the device hierarchy with `lsblk -f`, which adds filesystem type, label, UUID, and mount point columns that plain `lsblk` omits (plain `lsblk` lists device names, sizes, device types, and mount points without filesystem metadata or LVM free space). Modern hosts use **GPT** (GUID Partition Table, managed with `parted` or `gdisk`) rather than legacy 2 TiB-limited MBR. **LVM** wraps partitions as **Physical Volumes (PVs)**, pools them into a **Volume Group (VG)**, and carves out **Logical Volumes (LVs)** that can grow online without repartitioning whenever the Volume Group has free extents and the formatted filesystem supports online growth. [src:debian-storage] [src:arch-lvm]

Formatting writes the filesystem metadata and journal (`mkfs.ext4` or `mkfs.xfs`): `ext4` is a general-purpose journaling filesystem supporting both online growth and offline shrinking, while `XFS` supports online growth and, only on kernels and tools with shrink support, limited shrinking within the last allocation group rather than arbitrary volume shrinking. Every formatted volume carries a stable **UUID**, filesystem type, and optional label readable directly from block metadata via `blkid`. [src:man-lsblk] [src:debian-storage]

## Picture

```quarry-visual
caption: In this layout, the root (ext4) and var (XFS) logical volumes share one Volume Group (vg0) backed by partition /dev/nvme0n1p2. [src:arch-lvm]
alt: 'A top-down storage stack diagram: partition /dev/nvme0n1p2 -> Physical Volume (PV) -> Volume Group vg0 -> Logical Volumes root (ext4) and var (XFS).'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        D["/dev/nvme0n1p2"] --> PV[Physical Volume]
        PV --> VG[Volume Group: vg0]
        VG --> L1[LV root: ext4]
        VG --> L2[LV var: XFS]
    title: Linux block device and LVM stack
  alt: 'A top-down storage stack diagram: partition /dev/nvme0n1p2 -> Physical Volume (PV) -> Volume Group vg0 -> Logical Volumes root (ext4) and var (XFS).'
```

![A top-down storage stack diagram: partition /dev/nvme0n1p2 -> Physical Volume (PV) -> Volume Group vg0 -> Logical Volumes root (ext4) and var (XFS).](./assets/diagrams/block-devices-partitions-and-fs-picture-1.svg)

## Why it works

Data in RAM vanishes on power loss, so Linux writes persistent files onto block devices through journaling filesystems that replay interrupted metadata writes after a crash. [src:debian-storage] When an LVM Volume Group has free extents (either unallocated or added from another Physical Volume) and the filesystem supports online growth (such as `ext4` or `XFS`), `lvextend -r` expands both the logical volume and its mounted filesystem in one step. [src:arch-lvm]

## The rule

Always inspect `lsblk -f` and double-check the exact target device before partitioning or running `mkfs`, and prefer LVM when storage sizes may need to grow later. [src:man-lsblk] [src:arch-lvm]

## How to do it

1. List every disk, partition, LVM volume, filesystem type, and UUID with `lsblk -f`. [src:man-lsblk]
2. Inspect exact block UUIDs, filesystem types, and partition labels directly from block metadata with `sudo blkid`. [src:man-lsblk]
3. Inspect existing LVM layers with `sudo pvs`, `sudo vgs`, and `sudo lvs`. [src:arch-lvm]
4. Format a verified empty partition or logical volume with `sudo mkfs.ext4 -L data /dev/sdb1` (where `-L data` sets the filesystem label) or `sudo mkfs.xfs /dev/vg0/var`. [src:debian-storage]
5. Once a logical volume is mounted (such as `/dev/vg0/var` on `/var`) and its Volume Group has free extents, grow the logical volume and its filesystem together online with `sudo lvextend -r -L +10G /dev/vg0/var`. [src:arch-lvm]

## Worked example

```quarry-example
- id: linux/storage-mounts-and-backups/block-devices-partitions-and-fs/inspect-lsblk-and-lvm
  title: Inspect block devices, UUIDs, LVM volume group free space, and logical volumes
  code: |-
    lsblk -o NAME,SIZE,FSTYPE,UUID,MOUNTPOINT
    sudo vgs -o vg_name,vg_size,vg_free
    sudo lvs -o lv_name,vg_name,lv_size
  stdin: ""
  output: |
    NAME          SIZE FSTYPE      UUID                                   MOUNTPOINT
    nvme0n1       100G
    |-nvme0n1p1   512M vfat        A1B2-C3D4                              /boot/efi
    `-nvme0n1p2  99.5G LVM2_member Ab12Cd-3eF4-5gH6-7iJ8-9kL0-mN12-Op34Qr
      |-vg0-root   40G ext4        11111111-2222-4333-8444-555555555555   /
      `-vg0-var    30G xfs         66666666-7777-4888-8999-aaaaaaaaaaaa   /var
      VG  VSize  VFree
      vg0 99.49g 29.49g
      LV   VG  LSize
      root vg0 40.00g
      var  vg0 30.00g
  text: On this sample host, `lsblk -o NAME,SIZE,FSTYPE,UUID,MOUNTPOINT` prints the hierarchy from NVMe namespace `nvme0n1` through partitions, LVM logical volumes, and their filesystem UUIDs. `vgs` reports total and unallocated space in `vg0` (`29.49g` free here), and `lvs` lists each logical volume's size. [src:man-lsblk] [src:arch-lvm]
```

## Trace

```quarry-trace
caption: Follow the four layers from raw hardware to a formatted filesystem [src:debian-storage]
columns:
- Layer
- Example device
- Inspection tool
rows:
- cells:
  - Whole disk / namespace
  - '`/dev/nvme0n1`'
  - '`lsblk`, `fdisk -l`'
  text: '`/dev/nvme0n1` represents the whole NVMe namespace (a physical NVMe drive can expose multiple namespaces) and remains its device path after partitioning. [src:man-lsblk]'
- cells:
  - GPT partition
  - '`/dev/nvme0n1p2`'
  - '`lsblk`, `parted -l`'
  text: A contiguous range of sectors on the namespace, with its start and end recorded in the GPT partition table. [src:debian-storage]
- cells:
  - LVM Logical Volume
  - '`/dev/vg0/var`'
  - '`pvs`, `vgs`, `lvs`'
  text: Virtual block device allocated from a Volume Group so it can span disks or grow online. [src:arch-lvm]
- cells:
  - Filesystem
  - '`/dev/vg0/var`, formatted as ext4 or XFS'
  - '`lsblk -f`, `blkid`'
  text: Organizes directories, inodes, and metadata journaling on top of the block device so interrupted metadata writes can be replayed during mount recovery. [src:debian-storage]
```

## The trap

Running `mkfs.ext4` on the wrong block device, or on a whole disk `/dev/sdb` instead of partition `/dev/sdb1`, overwrites existing partition-table and filesystem metadata (non-interactive runs or `-F` proceed without prompting). Unlike `ext4`, which supports offline shrinking with `resize2fs`, XFS does not provide general-purpose shrinking (available shrink support depends on the kernel and tools and is limited to the last allocation group), so keeping unallocated space in a Volume Group avoids over-allocating an XFS logical volume at install time. [src:debian-storage] [src:arch-lvm]

## Quick checks

```quarry-quick
- id: linux/storage-mounts-and-backups/block-devices-partitions-and-fs/lsblk-vs-blkid
  q: Which command prints a tree of block devices, partitions, filesystem types, UUIDs, and mount points in one view?
  a: '`lsblk -f`.'
  why: '`lsblk` reads `/sys/block` and udev metadata to display parent-child disk, partition, and LVM relationships clearly.'
  cite: man-lsblk
- id: linux/storage-mounts-and-backups/block-devices-partitions-and-fs/lvm-layer-order
  q: In LVM, what is the exact order of abstractions from physical disk partition up to the mountable device?
  a: Physical Volume (PV) -> Volume Group (VG) -> Logical Volume (LV).
  why: Partitions become PVs, PVs pool into a VG, and LVs are carved out of the VG and formatted with a filesystem.
  cite: arch-lvm
- id: linux/storage-mounts-and-backups/block-devices-partitions-and-fs/ext4-vs-xfs-shrink
  q: How do `ext4` and `XFS` differ when you later want to shrink an oversized volume?
  a: '`ext4` supports offline shrinking (when unmounted), whereas `XFS` supports online growth and, only on kernels and tools that support it, limited shrinking within the last allocation group rather than arbitrary volume shrinking.'
  why: Because `ext4` can be shrunk offline with `resize2fs` while `XFS` lacks general-purpose shrinking beyond limited last-allocation-group support on capable kernels and tools, sizing an `XFS` volume conservatively matters far more than with `ext4`.
  cite: debian-storage
```
