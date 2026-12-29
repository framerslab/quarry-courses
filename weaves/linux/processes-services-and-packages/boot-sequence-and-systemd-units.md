---
id: d01fe6d7-7831-5778-9966-66b1605cfc04
slug: boot-sequence-and-systemd-units
title: Boot sequence and systemd services
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/processes-services-and-packages/boot-sequence-and-systemd-units
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: systemd-bootup
    publisher: systemd Project (freedesktop.org)
    title: 'bootup(7): System bootup process'
    url: https://www.freedesktop.org/software/systemd/man/latest/bootup.html
    accessed: "2026-12-09"
    license: LGPL-2.1+
  - id: systemd-service
    publisher: systemd Project (freedesktop.org)
    title: 'systemd.service(5): Service unit configuration'
    url: https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html
    accessed: "2026-12-09"
    license: LGPL-2.1+
  - id: man-systemctl
    publisher: systemd Project (freedesktop.org)
    title: 'systemctl(1): Control the systemd system and service manager'
    url: https://www.freedesktop.org/software/systemd/man/latest/systemctl.html
    accessed: "2026-12-09"
    license: LGPL-2.1+
---

# Boot sequence and systemd services

## In plain words

When a Linux machine powers on, **UEFI** firmware launches the **GRUB** bootloader, which loads the **Linux kernel** and a temporary **initramfs** into RAM; the kernel and `initramfs` then unlock and mount the real root filesystem before handing control to **PID 1 (`systemd`)**. From there, `systemd` brings the host up to a target state (such as `multi-user.target`) by starting declarative **unit files** managed with `systemctl`. [src:systemd-bootup] [src:systemd-service]

Each stage solves one bootstrap problem: UEFI initializes hardware and reads the EFI System Partition (`/boot/efi`); GRUB selects a kernel and boot parameters; `initramfs` supplies storage and encryption drivers needed to mount `/`; and `systemd` starts services in parallel according to dependency graphs rather than sequential init scripts. [src:systemd-bootup]

A `.service` unit file has three sections: `[Unit]` (description and ordering such as `After=network-online.target`), `[Service]` (the command `ExecStart=`, user `User=`, and restart policy `Restart=on-failure`), and `[Install]` (`WantedBy=multi-user.target`). Vendor units live in `/usr/lib/systemd/system/`, while custom units and drop-in overrides (`systemctl edit`) belong in `/etc/systemd/system/`. [src:systemd-service] [src:man-systemctl]

## Picture

```quarry-visual
caption: One common Linux boot sequence runs from UEFI and GRUB through the kernel and initramfs into systemd PID 1. [src:systemd-bootup]
alt: 'A five-stage horizontal timeline: 1. UEFI (Firmware), 2. GRUB (Load kernel), 3. Kernel (initramfs), 4. systemd (PID 1), 5. Services (sshd and web). [src:systemd-bootup]'
drawing:
  kind: mermaid
  params:
    source: |-
      timeline
        1. UEFI : Firmware
        2. GRUB : Load kernel
        3. Kernel : initramfs
        4. systemd : PID 1
        5. Services : sshd and web
    title: Linux boot sequence to systemd
  alt: 'Timeline schematic of five Linux boot stages: UEFI firmware, GRUB loader, Linux kernel with initramfs, systemd as PID 1, and started system services. [src:systemd-bootup]'
```

![Timeline schematic of five Linux boot stages: UEFI firmware, GRUB loader, Linux kernel with initramfs, systemd as PID 1, and started system services.](./assets/diagrams/boot-sequence-and-systemd-units-picture-1.svg)

## Why it works

Each boot failure symptom corresponds to a specific stage: firmware or GRUB prompts point to `/boot/efi` or kernel selection, an `initramfs` drop points to missing root storage or encryption drivers, and a stalled login target points to failed `systemd` units. [src:systemd-bootup] Keeping service startup, restart, and account settings in declarative unit files lets `systemd` resolve ordering dependencies in parallel (waiting for units listed in `After=` before launching `ExecStart=`), restart crashed daemons automatically under `Restart=on-failure`, and isolate drop-in overrides under `/etc/systemd/system/` from vendor files under `/usr/lib/systemd/system/`. [src:systemd-service]

## The rule

Distinguish `start`/`stop` (runtime state now) from `enable`/`disable` (installation symlinks that can affect activation at boot); run `sudo systemctl daemon-reload` after manually editing system unit files, whereas a successful `sudo systemctl edit` reloads the manager configuration automatically and places drop-in overrides under `/etc/systemd/system/`. [src:man-systemctl] [src:systemd-service]

## How to do it

1. Check whether a service is active and enabled with `systemctl status nginx` or list failed units with `systemctl --failed`. [src:man-systemctl]
2. Start and enable a service in one step with `sudo systemctl enable --now myapp.service`. [src:man-systemctl]
3. Inspect the on-disk unit file and drop-in override files with `systemctl cat nginx.service` (which reflects files on disk, even before `daemon-reload` updates the loaded definition). [src:man-systemctl]
4. Override a setting on a vendor service with `sudo systemctl edit nginx.service` instead of editing `/usr/lib/systemd/system/`. [src:systemd-service] [src:man-systemctl]
5. Reload `systemd`'s configuration cache with `sudo systemctl daemon-reload` after manually creating or modifying a `.service` file, then run `sudo systemctl restart myapp.service` to stop and start the unit with the updated definition. [src:man-systemctl]

## Worked example

```quarry-example
- id: linux/processes-services-and-packages/boot-sequence-and-systemd-units/write-and-enable-service
  title: 'Sample transcript: inspect, reload, enable, and verify an existing custom systemd service unit'
  code: |-
    cat /etc/systemd/system/metrics.service
    sudo systemctl daemon-reload
    sudo systemctl enable --now metrics.service
    systemctl is-active metrics.service
  stdin: ""
  output: |
    [Unit]
    Description=Local metrics collector
    After=network-online.target

    [Service]
    User=metrics
    ExecStart=/usr/local/bin/metrics-agent --port 9100
    Restart=on-failure
    RestartSec=5

    [Install]
    WantedBy=multi-user.target
    Created symlink /etc/systemd/system/multi-user.target.wants/metrics.service -> /etc/systemd/system/metrics.service.
    active
  text: In this sample host transcript, `/etc/systemd/system/metrics.service` already contains the shown directives, has no prior `multi-user.target.wants` symlink, and has the `metrics` user and `/usr/local/bin/metrics-agent` binary ready to start and reach the active state; `cat` prints the unit file, `daemon-reload` reloads systemd's unit definitions, `enable --now` creates the new `multi-user.target.wants` symlink and starts the unit, and `is-active` prints `active` once the service is active. [src:systemd-service] [src:man-systemctl]
```

## Trace

```quarry-trace
caption: Distinguish four `systemctl` lifecycle actions (creating enablement symlinks does not guarantee startup unless a boot target activates them) [src:man-systemctl]
columns:
- Command
- Changes running state now?
- Changes enablement symlinks?
rows:
- cells:
  - '`systemctl start app`'
  - Yes (starts now)
  - No (leaves enablement unchanged)
  text: Starts the unit now while leaving its enablement unchanged; a dependency or another activation mechanism can still start it after reboot. [src:man-systemctl]
- cells:
  - '`systemctl enable app`'
  - "No"
  - Yes (creates configured `[Install]` symlinks)
  text: By default, creates the configured `[Install]` enablement symlinks under `/etc/systemd/system/` and reloads the `systemd` manager configuration without starting the unit immediately; activation occurs later when a target or dependency pulls it in (verify with `systemctl is-enabled app`). [src:man-systemctl]
- cells:
  - '`systemctl enable --now app`'
  - Yes (starts now)
  - Yes (same symlinks as `enable`)
  text: Combines boot-time registration (creating the configured symlinks and reloading the manager configuration by default) with immediate launch when activating a newly installed service; inspect the live daemon with `systemctl status app`. [src:man-systemctl]
- cells:
  - '`systemctl reload app`'
  - Re-reads config without restarting the main PID (when supported)
  - "No"
  text: Runs `ExecReload=` for services that define it, applying configuration changes without a full stop/start cycle. [src:man-systemctl] [src:systemd-service]
```

## The trap

Direct edits to a vendor unit file under `/usr/lib/systemd/system/` can be overwritten when the package manager upgrades that package. Manually editing a unit in `/etc/systemd/system/` without running `sudo systemctl daemon-reload` leaves `systemd` using the previously loaded unit definition on `systemctl restart`. [src:systemd-service] [src:man-systemctl]

## Quick checks

```quarry-quick
- id: linux/processes-services-and-packages/boot-sequence-and-systemd-units/enable-vs-start
  q: You ran `sudo systemctl enable redis.service`, yet `systemctl is-active redis` reports `inactive`. Why?
  a: '`enable` creates installation symlinks for boot-time activation without starting the service now; pass `--now` (`systemctl enable --now`) or run `systemctl start` to start it right away.'
  why: The `[Install]` symlink (for example under `multi-user.target.wants/`) registers `redis.service` so `systemd` starts it when the host boots into that target, rather than starting the unit immediately.
  cite: man-systemctl
- id: linux/processes-services-and-packages/boot-sequence-and-systemd-units/why-initramfs
  q: What role does `initramfs` play between loading the Linux kernel and starting `systemd` from the real root disk?
  a: It provides an in-memory temporary root holding storage or encryption drivers needed to unlock and mount the real `/` filesystem.
  why: Without `initramfs`, a modular kernel could not load the drivers required to read its own root partition.
  cite: systemd-bootup
- id: linux/processes-services-and-packages/boot-sequence-and-systemd-units/daemon-reload-and-override
  q: On Host A, you manually edit `RestartSec=` inside `/etc/systemd/system/metrics.service` with a text editor. On Host B, you save a drop-in override for `nginx.service` using `sudo systemctl edit nginx.service`. On which host must you run `sudo systemctl daemon-reload` before restarting the service, and why did `systemctl edit` avoid modifying `/usr/lib/systemd/system/`?
  a: Only Host A (`metrics.service`) requires running `sudo systemctl daemon-reload` before `systemctl restart`, because a successful `systemctl edit` on Host B reloads `systemd`'s manager configuration automatically on save. `systemctl edit` writes a drop-in under `/etc/systemd/system/` so package upgrades to `/usr/lib/systemd/system/` do not overwrite your override.
  why: Until `daemon-reload` runs on Host A, `systemd` keeps the previously loaded unit definition in memory, so restarting `metrics.service` without reloading would run with the old `RestartSec=` value.
  cite: systemd-service
```
