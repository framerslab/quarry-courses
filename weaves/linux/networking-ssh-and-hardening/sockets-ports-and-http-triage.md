---
id: d3e3b456-9ff2-5250-9b4e-2d2500b4df5a
slug: sockets-ports-and-http-triage
title: Sockets, ports, ss, and curl triage
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/networking-ssh-and-hardening/sockets-ports-and-http-triage
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: man-ss
    publisher: Linux man-pages Project (man7.org)
    title: 'ss(8): another utility to investigate sockets'
    url: https://man7.org/linux/man-pages/man8/ss.8.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: man-curl
    publisher: curl Project (Daniel Stenberg)
    title: 'curl(1): transfer a URL'
    url: https://curl.se/docs/manpage.html
    accessed: "2026-12-09"
    license: MIT / curl
  - id: rfc-9293
    publisher: IETF (rfc-editor.org)
    title: 'RFC 9293: Transmission Control Protocol (TCP)'
    url: https://www.rfc-editor.org/rfc/rfc9293
    accessed: "2026-12-11"
    license: IETF Trust Legal Provisions
  - id: man-ip7
    publisher: Linux man-pages online, man7.org
    title: 'ip(7): Linux IPv4 protocol implementation'
    url: https://man7.org/linux/man-pages/man7/ip.7.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: nmap-ports
    publisher: Nmap Project (Gordon Lyon)
    title: 'Nmap Network Scanning, chapter 4: Port Scanning Overview'
    url: https://nmap.org/book/port-scanning.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: man-netstat
    publisher: Linux man-pages online, man7.org
    title: 'netstat(8): print network connections, routing tables, interface statistics'
    url: https://man7.org/linux/man-pages/man8/netstat.8.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: linuxteck-ss
    publisher: LinuxTeck
    title: "12 Simple ss Command in Linux Examples You Need"
    url: https://www.linuxteck.com/ss-command-in-linux/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: postgres-listen
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation, 19.3: Connections and Authentication (listen_addresses)'
    url: https://www.postgresql.org/docs/current/runtime-config-connection.html
    accessed: "2026-12-23"
    license: PostgreSQL License
  - id: man-lsof
    publisher: Linux man-pages online, man7.org
    title: 'lsof(8): list open files'
    url: https://man7.org/linux/man-pages/man8/lsof.8.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: everything-curl
    publisher: Daniel Stenberg, Everything curl
    title: 'Everything curl: Verbose'
    url: https://everything.curl.dev/usingcurl/verbose/index.html
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: curl-cert-dates
    publisher: Nick Janetakis
    title: Using curl to Check an SSL Certificate's Expiration Date and Details
    url: https://nickjanetakis.com/blog/using-curl-to-check-an-ssl-certificate-expiration-date-and-details
    accessed: "2026-12-24"
    license: All rights reserved
  - id: man-iptables-ext
    publisher: Linux man-pages online, man7.org
    title: 'iptables-extensions(8): list of extensions in the standard iptables distribution (REJECT)'
    url: https://man7.org/linux/man-pages/man8/iptables-extensions.8.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: man-tcp7
    publisher: Linux man-pages online, man7.org
    title: 'tcp(7): TCP protocol'
    url: https://man7.org/linux/man-pages/man7/tcp.7.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: man-ip-route
    publisher: Linux man-pages online, man7.org
    title: 'ip-route(8): routing table management'
    url: https://man7.org/linux/man-pages/man8/ip-route.8.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: man-proc-fd
    publisher: Linux man-pages online, man7.org
    title: 'proc_pid_fd(5): file descriptors'
    url: https://man7.org/linux/man-pages/man5/proc_pid_fd.5.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: iproute2-ss
    publisher: iproute2 project
    title: 'iproute2 source code: misc/ss.c (inet_addr_print)'
    url: https://github.com/iproute2/iproute2/blob/main/misc/ss.c
    accessed: "2026-12-29"
    license: GPL-2.0
---

# Sockets, ports, ss, and curl triage

## In plain words

Network services on Linux communicate through **sockets** bound to an IP address and a 16-bit TCP or UDP **port** (such as `22` for SSH, `80` for HTTP, or `443` for HTTPS). [src:man-ip7] [src:nmap-ports] `ss` maps listening sockets to their owning **PIDs**, and `curl` inspects HTTP headers, status codes, and TLS handshakes. [src:man-ss] [src:linuxteck-ss] [src:everything-curl]

Every TCP segment carries a source port, destination port, sequence and acknowledgment numbers, and control flags (`SYN`, `ACK`, `RST`), followed optionally by application payload. [src:rfc-9293] On a server, `sudo ss -tulnp` (modern replacement for deprecated `netstat`) lists listening TCP (`-t`) sockets and UDP (`-u`) sockets waiting for datagrams (`-l`) with numeric ports (`-n`) and owning process names and PIDs (`-p`). [src:man-ss] [src:man-netstat] [src:linuxteck-ss] Pay close attention to the **bind address**: `127.0.0.1:8080` accepts connections from the same machine only, whereas `0.0.0.0:8080` listens on every IPv4 address of the host. For one socket that takes IPv6 and IPv4 on every address `ss` prints `*:8080`, and for one that takes IPv6 only it prints `[::]:8080`. [src:man-ip7] [src:iproute2-ss]

A service that reports `Address already in use` found its port taken, usually by another listening socket, and one that refuses external clients may be bound to loopback only; the `ss` listing is the first place to look in either case. [src:linuxteck-ss] [src:man-ip7] Once the socket is open, test the application protocol directly from the shell with `curl -Iv https://example.com` (verbose TLS and response headers) or `curl -fsS http://127.0.0.1:8080/health` inside health-check scripts. [src:man-curl] [src:everything-curl]

## Picture

```quarry-visual
caption: The TCP header carries source and destination ports and flags such as `SYN`, `ACK`, and `RST`; any payload (such as HTTP or TLS bytes) follows. [src:rfc-9293]
alt: A labeled TCP packet header schematic pinpointing Src Port (Sender source port), Dst Port (Receiver dest port), Flags (SYN / ACK / RST flags), and Payload (example HTTP or TLS app bytes). [src:rfc-9293]
drawing:
  kind: labeled_schematic
  params:
    template: tcp_packet
    callouts:
    - x: 117
      "y": 40
      label: Sender source port
    - x: 183
      "y": 40
      label: Receiver dest port
    - x: 117
      "y": 112
      label: SYN / ACK / RST flags
    - x: 150
      "y": 161
      label: HTTP or TLS app bytes
  alt: Labeled schematic of a TCP packet header and payload [src:rfc-9293].
```

![Labeled schematic of a TCP packet header and payload.](./assets/diagrams/sockets-ports-and-http-triage-picture-1.svg)

## Why it works

TCP failure symptoms point toward different causes to verify: `Connection refused` (`RST`) typically indicates packets reached the host (with the firewall permitting them) and no process is listening on that IP and port, though an explicit firewall reject rule can also send `RST`, [src:rfc-9293] [src:nmap-ports] [src:man-iptables-ext] while a timeout commonly points to packets being dropped by a firewall or routing blackhole. [src:nmap-ports] [src:man-tcp7] [src:man-ip-route] Comparing `ss -tulnp` locally with `curl -Iv` locally versus remotely separates socket binding issues from network filtering and HTTP or TLS errors.

## The rule

Run `sudo ss -tulnp` (with `sudo` so PIDs are visible) to verify both the **bind address** (`127.0.0.1` vs `0.0.0.0`) and owning PID, [src:linuxteck-ss] [src:man-ip7] and use `curl -fsS` in automation so `curl` normally returns exit code `22` for HTTP 4xx and 5xx responses (with exceptions possible during authentication, such as certain `401` or `407` responses). [src:man-curl]

## How to do it

1. Run `sudo ss -tulnp` (using `sudo` so `ss` has permission to read other users' socket-to-PID metadata under `/proc`) [src:linuxteck-ss] [src:man-proc-fd] and inspect the `Local Address` column to distinguish loopback-only (`127.0.0.1`) binds from wildcard (`0.0.0.0`, `*`, or `[::]`) binds. [src:man-ip7] [src:iproute2-ss]
2. Find the listening process holding a specific port (such as 8080) with `sudo ss -ltnp 'sport = :8080'` or `sudo lsof -nP -iTCP:8080 -sTCP:LISTEN`. [src:man-ss] [src:man-lsof]
3. Test an endpoint locally before blaming a firewall: `curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/health`. [src:man-curl]
4. See the address `curl` tries, whether the TCP connection opens, the TLS certificate dates (when `curl`'s TLS library reports them), and the HTTP response headers together with `curl -Iv https://example.com`. (`-I` sends a `HEAD` request; for an endpoint that accepts only `GET`, leave it out.) [src:everything-curl] [src:curl-cert-dates]
5. Combine `-f`, `-s`, and `-S` in Bash health-check scripts (`curl -fsS http://127.0.0.1:8080/health`) to suppress progress meters while printing error messages and flagging HTTP failures. [src:man-curl]

## Worked example

```quarry-example
- id: linux/networking-ssh-and-hardening/sockets-ports-and-http-triage/find-port-owner-and-curl
  title: Identify the PID bound to port 8080 and probe its HTTP status with curl
  code: |-
    sudo ss -tulnp | grep -E 'Netid|:22|:8080'
    curl -fsSi http://127.0.0.1:8080/health
  stdin: ""
  output: |-
    Netid State  Recv-Q Send-Q Local Address:Port  Peer Address:Port Process
    tcp   LISTEN 0      128          0.0.0.0:22          0.0.0.0:*    users:(("sshd",pid=912,fd=3))
    tcp   LISTEN 0      128        127.0.0.1:8080        0.0.0.0:*    users:(("node",pid=2410,fd=19))
    HTTP/1.1 200 OK
    Content-Type: application/json
    Content-Length: 15

    {"status":"ok"}
  text: On a host where `sshd` (PID 912) binds `0.0.0.0:22` and `node` (PID 2410) binds `127.0.0.1:8080`, `ss -tulnp` shows both listening sockets and their PIDs, and `curl -fsSi` sends a `GET` to the loopback health endpoint and prints its `200 OK` status, headers, and JSON body.
```

## Trace

```quarry-trace
caption: Distinguish common socket and HTTP failure symptoms
columns:
- Symptom
- Likely cause
- First verification command
rows:
- cells:
  - '`Address already in use`'
  - Another socket is already bound to or listening on that port
  - '`sudo ss -ltnp ''sport = :PORT''`'
  text: Lists TCP listeners on the specified port and shows their PIDs when available; [src:man-ss] [src:linuxteck-ss] a socket that is bound without listening can also cause this error. [src:man-ip7]
- cells:
  - Works on `127.0.0.1`, refused remotely
  - App bound to `127.0.0.1` instead of `0.0.0.0`
  - '`sudo ss -tulnp` (check Local Address)'
  text: A listener bound to `127.0.0.1` cannot accept connections addressed to the host's external IP; [src:man-ip7] [src:postgres-listen] if no listener matches and the firewall permits the packet, the kernel normally sends the TCP reset (`RST`). [src:rfc-9293] [src:nmap-ports]
- cells:
  - Connection hangs until timeout
  - Firewall dropping packets or routing blackhole
  - '`sudo nft list ruleset` or `sudo ufw status`'
  text: Firewalls configured to DROP send no TCP `RST`, producing a silent hang until timeout. [src:nmap-ports] [src:man-tcp7]
- cells:
  - '`curl` exits `0` on HTTP 500'
  - Missing `-f` (`--fail`) flag on `curl`
  - '`curl -fsS URL`'
  text: Without `-f`, `curl` treats a received HTTP response as a transport success even on `500 Internal Server Error`. [src:man-curl]
```

## The trap

Using `curl -f` (`--fail`) while interactively debugging an HTTP `400` or `500` error suppresses the server's error response body, hiding diagnostic details; reserve `-fsS` for pass/fail scripts and drop `-f` (for example using `curl -v` without `-I`) when you need to read the response body. [src:man-curl]

## Quick checks

```quarry-quick
- id: linux/networking-ssh-and-hardening/sockets-ports-and-http-triage/ss-needs-sudo-for-pid
  q: You run `ss -tulnp` as a regular user and see `0.0.0.0:443` listening, but the `Process` column is blank. Why?
  a: Reading another user's process socket metadata in `/proc` requires elevated privileges; re-run with `sudo ss -tulnp`.
  why: A blank `Process` column under an unprivileged `ss -tulnp` usually means that the socket belongs to another user; running with `sudo` reveals the owning daemon PID (such as `nginx` or `sshd`) for `Address already in use` triage.
  cite: linuxteck-ss
- id: linux/networking-ssh-and-hardening/sockets-ports-and-http-triage/loopback-vs-wildcard-bind
  q: A service startup fails with `Address already in use` on port `8080`, and `sudo ss -ltnp 'sport = :8080'` shows `LISTEN 0 128 127.0.0.1:8080 0.0.0.0:* users:(("node",pid=2410,fd=19))`. Which process holds the port, which clients can connect to it, and what equivalent `lsof` command lists only TCP listeners on port `8080`?
  a: PID `2410` (`node`, file descriptor `19`) holds port `8080`, and because `Local Address:Port` is `127.0.0.1:8080`, only clients on the same machine can connect over loopback. The equivalent `lsof` command is `sudo lsof -nP -iTCP:8080 -sTCP:LISTEN`.
  why: Filtering `ss` with `'sport = :8080'` (or `lsof` with `-iTCP:8080 -sTCP:LISTEN`) isolates the exact process, file descriptor, and bind address causing the conflict without listing unrelated sockets.
  cite: man-lsof
- id: linux/networking-ssh-and-hardening/sockets-ports-and-http-triage/curl-fail-flag
  q: A cron health check runs `curl -s http://127.0.0.1:8080/health` and logs success even though the endpoint returned `503 Service Unavailable`. How do `-f` and `-S` change that behavior, and what exception still exists for `-f`?
  a: Adding `-f` (`--fail`) makes ordinary HTTP errors such as `404`, `500`, and `503` return exit code `22` instead of `0`, and `-S` prints the error message while `-s` keeps progress output quiet. However, some authentication-related `401` or `407` responses can slip through `--fail`.
  why: Because an HTTP error status alone does not make an otherwise successful plain `curl` transfer return a non-zero exit code, shell checks and `cron` jobs need `-fsS` (or an explicit `-w '%{http_code}'` check) so a `503` response does not pass an `if curl ...` check silently.
  cite: man-curl
```
