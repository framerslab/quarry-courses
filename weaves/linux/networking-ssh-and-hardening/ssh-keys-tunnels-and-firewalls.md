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
    publisher: OpenSSH Project, Debian Manpages
    title: 'sshd_config(5): OpenSSH daemon configuration file'
    url: https://manpages.debian.org/bookworm/openssh-server/sshd_config.5.en.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openssh-sshd8
    publisher: OpenSSH Project (OpenBSD)
    title: 'sshd(8): OpenSSH daemon'
    url: https://man.openbsd.org/sshd.8
    accessed: "2026-12-24"
    license: All rights reserved
  - id: redhat-openssh
    publisher: Red Hat
    title: 'Red Hat Enterprise Linux 9, Securing networks: Using secure communications between two systems with OpenSSH'
    url: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/securing_networks/assembly_using-secure-communications-between-two-systems-with-openssh_securing-networks
    accessed: "2026-12-24"
    license: All rights reserved
  - id: wikibooks-keys
    publisher: Wikibooks
    title: OpenSSH/Cookbook/Public Key Authentication
    url: https://en.wikibooks.org/wiki/OpenSSH/Cookbook/Public_Key_Authentication
    accessed: "2026-12-24"
    license: CC BY-SA
  - id: wikibooks-tunnels
    publisher: Wikibooks
    title: OpenSSH/Cookbook/Tunnels
    url: https://en.wikibooks.org/wiki/OpenSSH/Cookbook/Tunnels
    accessed: "2026-12-24"
    license: CC BY-SA
  - id: rfc-4254
    publisher: IETF (rfc-editor.org)
    title: 'RFC 4254: The Secure Shell (SSH) Connection Protocol'
    url: https://www.rfc-editor.org/rfc/rfc4254
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "7 TCP/IP Port Forwarding"
  - id: hetzner-ufw
    publisher: Hetzner Community
    title: Simple Firewall Management with UFW
    url: https://community.hetzner.com/tutorials/simple-firewall-management-with-ufw/
    accessed: "2026-12-25"
    license: MIT
  - id: ufw-manpage
    publisher: Canonical, Ubuntu Manpages
    title: 'ufw(8): program for managing a netfilter firewall'
    url: https://manpages.ubuntu.com/manpages/noble/man8/ufw.8.html
    accessed: "2026-12-25"
    license: All rights reserved
  - id: nft-manpage
    publisher: Netfilter Project
    title: 'nft(8): administration tool of the nftables framework for packet filtering and classification'
    url: https://www.netfilter.org/projects/nftables/manpage.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: arch-nftables
    publisher: ArchWiki
    title: nftables
    url: https://wiki.archlinux.org/title/Nftables
    accessed: "2026-12-24"
    license: GFDL 1.3 or later
  - id: sudoers-manual
    publisher: Sudo Project
    title: 'sudoers(5): default sudo security policy plugin'
    url: https://www.sudo.ws/docs/man/sudoers.man/
    accessed: "2026-12-23"
    license: Sudo License (ISC-style)
    section: Event logging
  - id: sudo-manual
    publisher: Sudo Project
    title: 'sudo(8): execute a command as another user'
    url: https://www.sudo.ws/docs/man/sudo.man/
    accessed: "2026-12-24"
    license: Sudo License (ISC-style)
    section: Security notes
  - id: ubuntu-openssh
    publisher: Canonical (Ubuntu Server documentation)
    title: OpenSSH server
    url: https://documentation.ubuntu.com/server/how-to/security/openssh-server/
    accessed: "2026-12-29"
    license: All rights reserved
---

# SSH keys, tunnels, ufw, nftables

## In plain words

Remote Linux administration runs over **SSH** (OpenSSH) using asymmetric **Ed25519 key pairs**, host aliases in `~/.ssh/config`, encrypted file transfers (`scp`/`sftp`), **port-forwarding tunnels** (`ssh -L`), `sshd_config` settings, and a default-deny **firewall** (`ufw` or `nftables`). [src:openssh-ssh] [src:redhat-openssh] [src:arch-nftables]

Public-key SSH installs only your `.pub` key into remote `~/.ssh/authorized_keys` (`ssh-copy-id`) while keeping your private key on your local machine (`chmod 700 ~/.ssh` and `chmod 600` on private keys and `~/.ssh/config`). On the server, `sshd` defaults to `StrictModes yes` and can reject key authentication if group or other write permissions exist on the user's home directory (`~`), `~/.ssh`, or `~/.ssh/authorized_keys`. [src:wikibooks-keys] [src:openssh-ssh] [src:openssh-sshd8] A `~/.ssh/config` block stores host aliases, usernames, ports, and `IdentityFile` paths. [src:openssh-config] With default client settings, a local tunnel such as `ssh -N -L 8080:127.0.0.1:5432 ops@bastion` (`-N` skips opening a remote shell so the connection only forwards ports) binds to local loopback on port `8080` (potentially on both IPv4 and IPv6 unless an explicit bind address such as `127.0.0.1:` is given) and forwards connections through the SSH server to `127.0.0.1:5432` as seen from `bastion`. [src:openssh-ssh] [src:openssh-config] [src:rfc-4254]

In `/etc/ssh/sshd_config` (or a drop-in under `/etc/ssh/sshd_config.d/`), `PermitRootLogin no` disables direct root SSH login, while `PasswordAuthentication no` and `KbdInteractiveAuthentication no` disable password and keyboard-interactive authentication methods after you have verified key login in a separate terminal. [src:openssh-sshd] [src:wikibooks-keys] Validate syntax with `sudo sshd -t` and keep an existing SSH session open while verifying a new login after reload. [src:openssh-sshd8] [src:wikibooks-keys] [src:redhat-openssh] A host firewall with a default-deny inbound policy drops unsolicited packets unless matched by an allow rule: `ufw` configures rules on Ubuntu/Debian (allowing the TCP port used by `sshd`, which defaults to `22`, before `ufw enable`), while Linux kernels execute packet filtering natively inside **nftables** (`nft list ruleset`). [src:hetzner-ufw] [src:nft-manpage] [src:arch-nftables]

## Picture

```quarry-visual
caption: SSH local port forwarding (`-L`) binds to local loopback by default (the bind address can be configured); the encrypted SSH tunnel (port 22 by default) ends at the SSH server, which opens a separate TCP connection to the forwarding target. [src:openssh-ssh] [src:openssh-config]
alt: 'A left-to-right diagram: the laptop SSH client holds an encrypted SSH -L connection through the firewall on port 22 to the bastion sshd. A local client then connects to loopback port 8080 on the laptop, and the bastion opens a separate TCP connection to the database on port 5432 for it.'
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

Setting `PasswordAuthentication no` and `KbdInteractiveAuthentication no` makes `sshd` refuse password and keyboard-interactive logins, so a guessed password opens no session. With public-key login, the client proves that it holds the private key, which stays off the server, and the server checks that the matching public key is authorized for the account. [src:openssh-sshd] [src:openssh-ssh] Enforcing a default-deny inbound policy in `ufw` or `nftables` adds a kernel-level packet filter independent of each daemon's bind address, dropping inbound traffic to a `0.0.0.0`-bound service whenever no allow rule matches its port or traffic. [src:nft-manpage] [src:hetzner-ufw]

## The rule

Keep an existing SSH session open during access changes: before disabling SSH password authentication, verify key-based login in a **second** terminal and validate `sshd_config` syntax with `sudo sshd -t`; [src:wikibooks-keys] [src:redhat-openssh] [src:openssh-sshd8] before enabling a default-deny firewall, allow the TCP port actually used by `sshd` (default `22`). [src:hetzner-ufw]

## How to do it

1. Generate a passphrase-protected Ed25519 key pair with `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C 'ops@workstation'` (answer no if it offers to overwrite an existing key) and install that public key with `ssh-copy-id -i ~/.ssh/id_ed25519.pub ops@192.0.2.25` (add `-p 2222` to `ssh-copy-id` when `sshd` listens on port 2222). [src:wikibooks-keys]
2. Define host aliases in `~/.ssh/config` (`Host prod`, `HostName`, `User`, `IdentityFile`, and `Port 2222` when `sshd` listens there) and restrict local permissions with `chmod 700 ~/.ssh && chmod 600 ~/.ssh/config`. [src:openssh-config] [src:openssh-ssh]
3. Copy a file into your home directory on the server with `scp report.tar.gz prod:`, which replaces a file of the same name there without asking. [src:redhat-openssh] For a tunnel, run `ssh -N -L 127.0.0.1:5433:127.0.0.1:5432 prod` in a terminal of its own: it opens no remote shell and holds that terminal until you press `Ctrl+C`. [src:openssh-ssh]
4. Log in with `ssh prod` and keep that session open for the next steps. In a **second** terminal, test the key alone with `ssh -S none -o PreferredAuthentications=publickey prod`; `-S none` makes a fresh login instead of reusing an open connection. [src:redhat-openssh] [src:wikibooks-keys]
5. In the open session on the server, write `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, and `PermitRootLogin no` in `/etc/ssh/sshd_config.d/99-hardening.conf`. Check the syntax with `sudo sshd -t`, then run `sudo sshd -T` and see that all three read `no`. The first value read wins, so when an earlier file such as `50-cloud-init.conf` says `yes`, change it there before you go on. (Add `-C` with a user and address when the configuration has `Match` blocks.) [src:openssh-sshd] [src:openssh-sshd8]
6. Reload the service, which is named `ssh` on Ubuntu and `sshd` on Red Hat systems: `sudo systemctl reload ssh` or `sudo systemctl reload sshd`. Then make a new login from the second terminal. [src:ubuntu-openssh] [src:redhat-openssh]
7. With `ufw`, allow the SSH port first: `sudo ufw allow OpenSSH && sudo ufw default deny incoming && sudo ufw enable`. Use `sudo ufw allow 2222/tcp` in place of `OpenSSH` when `sshd` listens on port 2222. Add a rule such as `sudo ufw allow 443/tcp` only for a service that everyone should reach. Check with `sudo ufw status verbose`, and make a new login before you close the open session. [src:hetzner-ufw] [src:ufw-manpage]
8. With `nftables` instead, give an `input` base chain in an `inet` table `policy drop` and these accept rules: `iif lo accept`, `ct state established,related accept`, `meta l4proto ipv6-icmp accept` (IPv6 needs it to find its neighbors on the link), and `tcp dport 22 accept` with your own SSH port. List a further port, as in `tcp dport { 22, 443 } accept`, only for a service that everyone should reach. Load it with `sudo nft -f /etc/nftables.conf` (a `flush ruleset` line at its top removes every rule loaded before), inspect it with `sudo nft list ruleset`, and make a new login before you close the open session. [src:arch-nftables] [src:nft-manpage]

## Worked example

```quarry-example
- id: linux/networking-ssh-and-hardening/ssh-keys-tunnels-and-firewalls/harden-sshd-and-ufw
  title: 'Sample transcript: validate hardened sshd drop-in settings and inspect an active default-deny firewall'
  code: |-
    cat /etc/ssh/sshd_config.d/99-hardening.conf
    sudo sshd -t && echo "sshd config OK"
    sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication) '
    sudo ufw status verbose
  stdin: ""
  output: |
    PermitRootLogin no
    PasswordAuthentication no
    KbdInteractiveAuthentication no
    sshd config OK
    permitrootlogin no
    passwordauthentication no
    kbdinteractiveauthentication no
    Status: active
    Logging: on (low)
    Default: deny (incoming), allow (outgoing), disabled (routed)
    New profiles: skip

    To                         Action      From
    --                         ------      ----
    22/tcp (OpenSSH)           ALLOW IN    Anywhere
    443/tcp                    ALLOW IN    Anywhere
  text: This sample is from a host that also serves a public website. `cat` shows the three lines of the drop-in, `sudo sshd -t` finds no syntax error, so `echo` prints `sshd config OK`, and `sudo sshd -T` shows the value that `sshd` takes for each of the three settings. `sudo ufw status verbose` shows the default-deny inbound policy with `22/tcp` and `443/tcp` allowed. The transcript does not replace the login test from a second terminal. Output varies with the host's files and rules. [src:openssh-sshd8] [src:ufw-manpage]
```

## Trace

```quarry-trace
caption: Inspect five SSH and host-firewall controls on a Linux server
columns:
- Control
- Setting / Command
- Effect
rows:
- cells:
  - Keys in place of passwords
  - '`PubkeyAuthentication yes` with your public key in `~/.ssh/authorized_keys`; `PasswordAuthentication no` and `KbdInteractiveAuthentication no`'
  - Admits a client that proves it holds the matching private key, and turns off password and keyboard-interactive logins [src:openssh-sshd]
  text: Use `sudo sshd -T` to inspect the effective global configuration, and add `-C` with connection parameters (such as `user=...`) to evaluate applicable `Match` directives. [src:openssh-sshd8]
- cells:
  - No direct root SSH
  - '`PermitRootLogin no`'
  - Disables direct SSH login as `root` so operators sign in with named accounts and escalate via `sudo` [src:openssh-sshd] [src:redhat-openssh]
  text: With named user logins, when `sudo` command logging is enabled, its logs identify the invoking account and record the command run through `sudo` (standard `sudo` logs do not list each command subsequently typed inside a privileged shell). [src:sudoers-manual] [src:sudo-manual]
- cells:
  - Config syntax check
  - '`sudo sshd -t`'
  - Only checks configuration validity and host-key sanity [src:openssh-sshd8]
  text: Validates `/etc/ssh/sshd_config`, included `/etc/ssh/sshd_config.d/*.conf` drop-ins, and host keys before you reload the service [src:openssh-sshd8] [src:openssh-sshd] [src:redhat-openssh]; for most OpenSSH keywords, the first value in parsing order (including included files) wins, though some directives accumulate values and applicable `Match` blocks can override global settings. [src:openssh-sshd]
- cells:
  - SSH local tunnel
  - '`ssh -N -L 5433:10.0.1.20:5432 bastion`'
  - Listens locally on loopback port `5433` by default without a remote shell (`-N`) and has `bastion` connect directly to `10.0.1.20:5432` (specify `127.0.0.1:` to require an IPv4 loopback listener regardless of `GatewayPorts`) [src:openssh-ssh] [src:openssh-config] [src:rfc-4254]
  text: '`bastion` connects directly to the numeric target `10.0.1.20:5432` without a DNS lookup (and resolves hostnames from `bastion` when a name is used), letting a local client reach an internal database not directly routable from the workstation. [src:openssh-ssh] [src:rfc-4254] [src:wikibooks-tunnels]'
- cells:
  - Default-deny firewall
  - '`ufw default deny incoming` (updates the active policy immediately if UFW is enabled, and applies when UFW is enabled if UFW is inactive) [src:ufw-manpage] / `nftables` `input` base chain with `policy drop`'
  - Drops unsolicited inbound packets that do not match an explicit allow rule once enabled or loaded [src:hetzner-ufw] [src:nft-manpage]
  text: Read the rules with `sudo ufw status verbose` or `sudo nft list ruleset`, and compare the SSH port they allow with the port that `sudo ss -ltnp` shows for `sshd`. [src:ufw-manpage] [src:arch-nftables]
```

## The trap

Two configuration mistakes can cause remote SSH lockouts. Enabling `ufw` without allowing the TCP port used by `sshd` (default `22`), or loading a custom `nftables` `input` base chain with `policy drop` without allowing both the active SSH port and established/related return packets, can drop new SSH connections and interrupt administrative sessions that lack a matching allow rule. [src:hetzner-ufw] [src:ufw-manpage] [src:nft-manpage] Likewise, setting `PasswordAuthentication no` before key login works, or leaving group or other write permissions on `~`, `~/.ssh`, or `~/.ssh/authorized_keys` so `sshd` rejects keys under `StrictModes yes` (corrected with `chmod g-w,o-w ~`, `chmod 700 ~/.ssh`, and `chmod 600 ~/.ssh/authorized_keys`), can leave no working login method once the current session closes. [src:redhat-openssh] [src:openssh-sshd8] [src:wikibooks-keys]

## Quick checks

```quarry-quick
- id: linux/networking-ssh-and-hardening/ssh-keys-tunnels-and-firewalls/authorized-keys-strictmodes
  q: You copied your public key into `~/.ssh/authorized_keys`, yet `sshd` refuses key authentication. What permission mistake commonly causes this?
  a: With `StrictModes yes` enabled, group or other write access on the user's home directory (`~`), `~/.ssh`, or `~/.ssh/authorized_keys` can cause `sshd` to reject the key. Remove group and other write access wherever it occurs (for example, `chmod g-w,o-w ~`, `chmod 700 ~/.ssh`, and `chmod 600 ~/.ssh/authorized_keys`).
  why: If another account can write to `~`, `~/.ssh`, or `~/.ssh/authorized_keys`, it could substitute or append its own public key; inspect permissions with `ls -ld ~ ~/.ssh ~/.ssh/authorized_keys` to locate which path has group or other write bits.
  cite: openssh-sshd8
- id: linux/networking-ssh-and-hardening/ssh-keys-tunnels-and-firewalls/ssh-local-tunnel-direction
  q: You run `ssh -N -L 127.0.0.1:6380:10.0.2.15:6379 ops@bastion` to reach an internal TCP service that is not directly routable from your workstation. Which local address and port does your client connect to, which host opens the TCP connection to `10.0.2.15:6379`, and what does prefixing `127.0.0.1:` specify?
  a: Connect to `127.0.0.1:6380` on your workstation. The `bastion` SSH server opens the TCP connection directly to `10.0.2.15:6379` (without a DNS lookup), and prefixing `127.0.0.1:` explicitly binds an IPv4-only local loopback listener rather than relying on the default bind behavior (which can bind both IPv4 and IPv6 or follow `GatewayPorts`).
  why: In `-L [bind_address:]local_port:target_host:target_port`, the client listens on the workstation while the remote SSH server dials `target_host:target_port` on its own network.
  cite: openssh-ssh
- id: linux/networking-ssh-and-hardening/ssh-keys-tunnels-and-firewalls/firewall-ssh-lockout-order
  q: On a remote server with no existing `ufw` rules and the stock `OpenSSH` application profile (`22/tcp`), `/etc/ssh/sshd_config` sets `Port 2222`. An operator plans to run `sudo ufw allow OpenSSH && sudo ufw default deny incoming && sudo ufw enable`. What goes wrong with that sequence, and which `ufw` allow rule is required instead?
  a: The `OpenSSH` profile opens default port `22/tcp` rather than `2222/tcp`, so enabling `default deny incoming` drops new inbound SSH connections on port `2222`. Replace `sudo ufw allow OpenSSH` with `sudo ufw allow 2222/tcp` before setting `default deny incoming` and enabling `ufw`.
  why: Match the firewall allow rule to the actual TCP port `sshd` listens on (verifiable with `sudo ss -tulnp`) and confirm a new SSH login succeeds before closing your active session.
  cite: hetzner-ufw
```
