---
id: "22851a7c-cde8-5db5-8553-db7e63c2fceb"
slug: ssh-keys-tunnels-and-firewalls
title: SSH keys, tunnels, ufw, nftables
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/networking-ssh-and-hardening/ssh-keys-tunnels-and-firewalls
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: openssh-ssh
    publisher: OpenSSH Project (OpenBSD)
    title: 'ssh(1): OpenSSH remote login client'
    url: https://man.openbsd.org/ssh
    accessed: "2026-12-09"
    license: ISC / BSD
  - id: openssh-config
    publisher: OpenSSH Project (OpenBSD)
    title: 'ssh_config(5): OpenSSH client configuration file'
    url: https://man.openbsd.org/ssh_config
    accessed: "2026-12-09"
    license: ISC / BSD
  - id: openssh-sshd
    publisher: OpenSSH Project (OpenBSD)
    title: 'sshd_config(5): OpenSSH daemon configuration file'
    url: https://man.openbsd.org/sshd_config
    accessed: "2026-12-09"
    license: ISC / BSD
  - id: nftables-wiki
    publisher: Netfilter Project
    title: 'nftables Wiki: Quick Reference and Host Firewalls'
    url: https://wiki.nftables.org/
    accessed: "2026-12-09"
    license: GPLv2
---

# SSH keys, tunnels, ufw, nftables

## In plain words

Remote Linux administration runs over **SSH** (OpenSSH) using asymmetric **Ed25519 key pairs**, host aliases in `~/.ssh/config`, encrypted file transfers (`scp`/`sftp`), **port-forwarding tunnels** (`ssh -L`), `sshd_config` settings, and a default-deny **firewall** (`ufw` or `nftables`). [src:openssh-ssh] [src:nftables-wiki]

Public-key SSH installs only your `.pub` key into remote `~/.ssh/authorized_keys` (`ssh-copy-id`) while keeping your private key on your local machine (`chmod 700 ~/.ssh` and `chmod 600` on private keys and `~/.ssh/config`). On the server, `sshd` defaults to `StrictModes yes` and can reject key authentication if group or other write permissions exist on the user's home directory (`~`), `~/.ssh`, or `~/.ssh/authorized_keys`. A `~/.ssh/config` block stores host aliases, usernames, ports, and `IdentityFile` paths. With default client settings, a local tunnel such as `ssh -N -L 8080:127.0.0.1:5432 ops@bastion` (`-N` skips opening a remote shell so the connection only forwards ports) binds to local loopback on port `8080` (potentially on both IPv4 and IPv6 unless an explicit bind address such as `127.0.0.1:` is given) and forwards connections through the SSH server to `127.0.0.1:5432` as seen from `bastion`. [src:openssh-ssh] [src:openssh-config] [src:openssh-sshd]

In `/etc/ssh/sshd_config` (or a drop-in under `/etc/ssh/sshd_config.d/`), `PermitRootLogin no` disables direct root SSH login, while `PasswordAuthentication no` and `KbdInteractiveAuthentication no` disable password and keyboard-interactive authentication methods after you have verified key login in a separate terminal. Validate syntax with `sudo sshd -t` and keep an existing SSH session open while verifying a new login after reload. A host firewall with a default-deny inbound policy drops unsolicited packets unless matched by an allow rule: `ufw` configures rules on Ubuntu/Debian (allowing the TCP port used by `sshd`, which defaults to `22`, before `ufw enable`), while Linux kernels execute packet filtering natively inside **nftables** (`nft list ruleset`). [src:openssh-sshd] [src:nftables-wiki]

## Picture

```quarry-visual
caption: SSH local port forwarding (`-L`) binds to local loopback by default (the bind address can be configured); the encrypted SSH tunnel (port 22 by default) ends at the SSH server, which opens a separate TCP connection to the forwarding target. [src:openssh-ssh]
alt: 'A left-to-right diagram: a local client connects over loopback port 8080 to the laptop SSH client, which opens an encrypted SSH -L connection through the firewall on port 22 to the bastion sshd, and the bastion opens a separate TCP connection to the database on port 5432. [src:openssh-ssh]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        C[Local client] -->|Loopback :8080| S[Laptop SSH client]
        S -->|Encrypted SSH -L| FW{Firewall port 22}
        FW -->|Allow| B[Bastion sshd]
        B -->|TCP connection| DB[(DB :5432)]
    title: SSH port forwarding and host firewall
  alt: Flowchart of SSH local port forwarding through a host firewall [src:openssh-ssh].
```

![Flowchart of SSH local port forwarding through a host firewall.](./assets/diagrams/ssh-keys-tunnels-and-firewalls-picture-1.svg)

## Why it works

Setting `PasswordAuthentication no` and `KbdInteractiveAuthentication no` rejects SSH password and keyboard-interactive login attempts while keeping the client's private key off the server and verifying only the authorized public key in `~/.ssh/authorized_keys`. [src:openssh-sshd] Enforcing a default-deny inbound policy in `ufw` or `nftables` adds a kernel-level packet filter independent of each daemon's bind address, dropping inbound traffic to a `0.0.0.0`-bound service whenever no allow rule matches its port or traffic. [src:nftables-wiki]

## The rule

Keep an existing SSH session open during access changes: before disabling SSH password authentication, verify key-based login in a **second** terminal and validate `sshd_config` syntax with `sudo sshd -t`; before enabling a default-deny firewall, allow the TCP port actually used by `sshd` (default `22`). [src:openssh-sshd] [src:nftables-wiki]

## How to do it

1. Generate a passphrase-protected Ed25519 key pair with `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C 'ops@workstation'` and install that public key with `ssh-copy-id -i ~/.ssh/id_ed25519.pub ops@192.0.2.25`. [src:openssh-ssh]
2. Define host aliases in `~/.ssh/config` (`Host prod`, `HostName`, `User`, `IdentityFile`) and restrict local permissions (`chmod 700 ~/.ssh && chmod 600 ~/.ssh/config`). [src:openssh-config]
3. Transfer files over SSH with `scp report.tar.gz prod:/tmp/` (or interactive `sftp prod`) and open a local tunnel without a remote shell (`-N`) using `ssh -N -L 127.0.0.1:5433:127.0.0.1:5432 prod` (passing `127.0.0.1:` requests an IPv4-only listener). [src:openssh-ssh]
4. Verify public-key authentication alone in a **second** terminal with `ssh -o PreferredAuthentications=publickey ops@host`, add `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, and `PermitRootLogin no` in `/etc/ssh/sshd_config.d/99-hardening.conf`, validate with `sudo sshd -t`, check the effective values with `sudo sshd -T` (confirming no earlier file overrides your drop-in), reload `sshd`, and verify a new login while keeping your original session open for the firewall step. [src:openssh-sshd]
5. Configure a default-deny inbound firewall by allowing the active SSH port before setting the default-deny policy or activating it: for `ufw` on default port 22 (whose default base rules already accept loopback and established/related return traffic), run `sudo ufw allow OpenSSH && sudo ufw allow 443/tcp && sudo ufw default deny incoming && sudo ufw enable` (substitute `sudo ufw allow 2222/tcp` for `OpenSSH` if `sshd` listens on custom port `2222`) and verify with `sudo ufw status verbose`. With native `nftables`, define an `inet` table and an `input` base chain with `policy drop` that explicitly allows loopback (`iif lo accept`), established/related return traffic (`ct state established,related accept`), and the active SSH and HTTPS ports (`tcp dport { 22, 443 } accept`, replacing `22` with your custom SSH port such as `2222` if changed), load it with `sudo nft -f /etc/nftables.conf`, and inspect with `sudo nft list ruleset`. After activating either firewall, confirm a new SSH login succeeds before closing your original session. [src:nftables-wiki]

## Worked example

```quarry-example
- id: linux/networking-ssh-and-hardening/ssh-keys-tunnels-and-firewalls/harden-sshd-and-ufw
  title: 'Sample transcript: validate hardened sshd drop-in settings and inspect an active default-deny firewall'
  code: |-
    cat /etc/ssh/sshd_config.d/99-hardening.conf
    sudo sshd -t && echo "sshd config OK"
    sudo ufw status verbose
  stdin: ""
  output: |
    PermitRootLogin no
    PasswordAuthentication no
    KbdInteractiveAuthentication no
    sshd config OK
    Status: active
    Logging: on (low)
    Default: deny (incoming), allow (outgoing), disabled (routed)
    New profiles: skip

    To                         Action      From
    --                         ------      ----
    22/tcp (OpenSSH)           ALLOW IN    Anywhere
    443/tcp                    ALLOW IN    Anywhere
  text: In this sample host transcript where `/etc/ssh/sshd_config.d/99-hardening.conf` holds the three shown directives, the full `sshd` configuration passes syntax validation, and `ufw` is active with a default-deny incoming policy allowing `OpenSSH` (`22/tcp`) and `443/tcp`, `cat` displays the drop-in, `sudo sshd -t` exits silently with status `0` so the following `&& echo "sshd config OK"` prints `sshd config OK` (key login is verified separately in a second terminal), and `sudo ufw status verbose` prints the active firewall policy and rules (exact output depends on the host's files, SSH configuration, and firewall state). [src:openssh-sshd] [src:nftables-wiki]
```

## Trace

```quarry-trace
caption: Inspect five SSH and host-firewall controls on a Linux server [src:openssh-sshd] [src:nftables-wiki]
columns:
- Control
- Setting / Command
- Effect
rows:
- cells:
  - Ed25519 key auth
  - '`PubkeyAuthentication yes` + installed `.pub` key; `PasswordAuthentication no` and `KbdInteractiveAuthentication no`'
  - Authenticates with installed public keys and disables SSH password and keyboard-interactive password prompts [src:openssh-sshd]
  text: Use `sudo sshd -T` to inspect the effective global configuration, and add `-C` with connection parameters (such as `user=...`) to evaluate applicable `Match` directives. [src:openssh-sshd]
- cells:
  - No direct root SSH
  - '`PermitRootLogin no`'
  - Disables direct SSH login as `root` so operators sign in with named accounts and escalate via `sudo` [src:openssh-sshd]
  text: With named user logins, when `sudo` command logging is enabled, its logs identify the invoking account and record the command run through `sudo` (standard `sudo` logs do not list each command subsequently typed inside a privileged shell). [src:openssh-sshd]
- cells:
  - Config syntax check
  - '`sudo sshd -t`'
  - Checks configuration validity and host-key sanity, exiting `0` on success (though warnings, such as for a deprecated option, can be printed) and non-zero on failure [src:openssh-sshd]
  text: Validates `/etc/ssh/sshd_config`, included `/etc/ssh/sshd_config.d/*.conf` drop-ins, and host keys before `systemctl reload sshd` (file and line details depend on the error; for example, a missing host key can produce a diagnostic without a config line number, exiting `0` if another usable host key is available or non-zero if none are usable); for most OpenSSH keywords, the first value in parsing order (including included files) wins, though some directives accumulate values and applicable `Match` blocks can override global settings. [src:openssh-sshd]
- cells:
  - SSH local tunnel
  - '`ssh -N -L 5433:10.0.1.20:5432 bastion`'
  - Listens locally on loopback port `5433` by default without a remote shell (`-N`) and has `bastion` connect directly to `10.0.1.20:5432` (specify `127.0.0.1:` to require an IPv4 loopback listener regardless of `GatewayPorts`) [src:openssh-ssh]
  text: '`bastion` connects directly to the numeric target `10.0.1.20:5432` without a DNS lookup (and resolves hostnames from `bastion` when a name is used), letting a local client reach an internal database not directly routable from the workstation. [src:openssh-ssh]'
- cells:
  - Default-deny firewall
  - '`ufw default deny incoming` (updates the active policy immediately if UFW is enabled, and applies when UFW is enabled if UFW is inactive) / `nftables` `input` base chain with `policy drop`'
  - Drops unsolicited inbound packets that do not match an explicit allow rule once enabled or loaded [src:nftables-wiki]
  text: Inspect active policies and allow rules with `sudo ufw status verbose` or `sudo nft list ruleset` to confirm that the SSH port in the ruleset matches the port `sshd` is listening on. [src:nftables-wiki]
```

## The trap

Two configuration mistakes frequently cause remote SSH lockouts. Enabling `ufw` without allowing the TCP port used by `sshd` (default `22`), or loading a custom `nftables` `input` base chain with `policy drop` without allowing both the active SSH port and established/related return packets, can drop new SSH connections and interrupt administrative sessions that lack a matching allow rule. Likewise, setting `PasswordAuthentication no` before key login works, or leaving group or other write permissions on `~`, `~/.ssh`, or `~/.ssh/authorized_keys` so `sshd` rejects keys under `StrictModes yes` (corrected with `chmod g-w,o-w ~`, `chmod 700 ~/.ssh`, and `chmod 600 ~/.ssh/authorized_keys`), can leave no working login method once the current session closes. [src:openssh-sshd] [src:nftables-wiki]

## Quick checks

```quarry-quick
- id: linux/networking-ssh-and-hardening/ssh-keys-tunnels-and-firewalls/authorized-keys-strictmodes
  q: You copied your public key into `~/.ssh/authorized_keys`, yet `sshd` refuses key authentication. What permission mistake commonly causes this?
  a: With `StrictModes yes` enabled, group or other write access on the user's home directory (`~`), `~/.ssh`, or `~/.ssh/authorized_keys` can cause `sshd` to reject the key. Remove group and other write access wherever it occurs (for example, `chmod g-w,o-w ~`, `chmod 700 ~/.ssh`, and `chmod 600 ~/.ssh/authorized_keys`).
  why: If another account can write to `~`, `~/.ssh`, or `~/.ssh/authorized_keys`, it could substitute or append its own public key; inspect permissions with `ls -ld ~ ~/.ssh ~/.ssh/authorized_keys` to locate which path has group or other write bits.
  cite: openssh-sshd
- id: linux/networking-ssh-and-hardening/ssh-keys-tunnels-and-firewalls/ssh-local-tunnel-direction
  q: You run `ssh -N -L 127.0.0.1:6380:10.0.2.15:6379 ops@bastion` to reach an internal TCP service that is not directly routable from your workstation. Which local address and port does your client connect to, which host opens the TCP connection to `10.0.2.15:6379`, and what does prefixing `127.0.0.1:` specify?
  a: Connect to `127.0.0.1:6380` on your workstation. The `bastion` SSH server opens the TCP connection directly to `10.0.2.15:6379` (without a DNS lookup), and prefixing `127.0.0.1:` explicitly binds an IPv4-only local loopback listener rather than relying on the default bind behavior (which can bind both IPv4 and IPv6 or follow `GatewayPorts`).
  why: In `-L [bind_address:]local_port:target_host:target_port`, the client listens on the workstation while the remote SSH server dials `target_host:target_port` on its own network.
  cite: openssh-ssh
- id: linux/networking-ssh-and-hardening/ssh-keys-tunnels-and-firewalls/firewall-ssh-lockout-order
  q: On a remote server with no existing `ufw` rules and the stock `OpenSSH` application profile (`22/tcp`), `/etc/ssh/sshd_config` sets `Port 2222`. An operator plans to run `sudo ufw allow OpenSSH && sudo ufw default deny incoming && sudo ufw enable`. What goes wrong with that sequence, and which `ufw` allow rule is required instead?
  a: The `OpenSSH` profile opens default port `22/tcp` rather than `2222/tcp`, so enabling `default deny incoming` drops new inbound SSH connections on port `2222`. Replace `sudo ufw allow OpenSSH` with `sudo ufw allow 2222/tcp` before setting `default deny incoming` and enabling `ufw`.
  why: Match the firewall allow rule to the actual TCP port `sshd` listens on (verifiable with `sudo ss -tulnp` or `sudo sshd -T`) and confirm a new SSH login succeeds before closing your active session.
  cite: nftables-wiki
```
