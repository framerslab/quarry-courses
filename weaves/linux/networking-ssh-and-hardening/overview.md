---
id: "6b0063ab-6341-5e1f-962e-6f0baf13669a"
slug: overview
title: Networking, SSH, and hardening
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/networking-ssh-and-hardening
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - interfaces-routing-and-dns
  - sockets-ports-and-http-triage
  - ssh-keys-tunnels-and-firewalls
---

# Networking, SSH, and hardening

## The story

Inspect Linux network interfaces, routing tables, and DNS resolution, diagnose listening ports and HTTP/TLS endpoints with ss and curl, and configure remote host access using Ed25519 SSH keys, tunnels, sshd settings, and ufw or nftables firewalls.

## Vocabulary

```quarry-vocab
- id: cidr-prefix
  term: CIDR prefix
  plain: Slash notation such as 192.168.1.20/24 specifying how many leading bits identify the local network versus host addresses.
- id: default-gateway
  term: default gateway
  plain: The next-hop router to which the Linux kernel sends packets whose destination matches no more specific route.
- id: listening-socket
  term: listening socket
  plain: A TCP socket bound to an IP address and port where a process waits to accept connections; a bound UDP socket receives datagrams without connections.
- id: port-forwarding
  term: SSH port forwarding
  plain: Listening on a local or remote TCP port and forwarding connections through an encrypted SSH session to a target host and port.
- id: default-deny-firewall
  term: default-deny host firewall
  plain: A packet filter policy (configured with ufw or nftables) that drops unsolicited inbound traffic while explicitly allowing required ports such as SSH and HTTPS.
```
