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
  - id: unix-se-port
    publisher: Stack Exchange (unix.stackexchange.com)
    title: Finding the PID of the process using a specific port
    url: https://unix.stackexchange.com/questions/106561/finding-the-pid-of-the-process-using-a-specific-port
    accessed: "2026-12-09"
    license: CC BY-SA 4.0
  - id: rfc-9293
    publisher: IETF (rfc-editor.org)
    title: 'RFC 9293: Transmission Control Protocol (TCP)'
    url: https://www.rfc-editor.org/rfc/rfc9293
    accessed: "2026-12-11"
    license: IETF Trust Legal Provisions
---

# Sockets, ports, ss, and curl triage

## In plain words

Network services on Linux communicate through **sockets** bound to an IP address and a 16-bit TCP or UDP **port** (such as `22` for SSH, `80` for HTTP, or `443` for HTTPS). `ss` maps listening sockets to their owning **PIDs**, and `curl` inspects HTTP headers, status codes, and TLS handshakes. [src:man-ss] [src:man-curl]

Every TCP segment carries a source port, destination port, sequence and acknowledgment numbers, and control flags (`SYN`, `ACK`, `RST`), followed optionally by application payload. [src:rfc-9293] On a server, `sudo ss -tulnp` (modern replacement for deprecated `netstat`) lists every listening TCP (`-t`) and UDP (`-u`) socket (`-l`) with numeric ports (`-n`) and owning process names and PIDs (`-p`). Pay close attention to the **bind address**: `127.0.0.1:8080` accepts connections from the same machine only, whereas `0.0.0.0:8080` or `[::]:8080` listens on every network interface. [src:man-ss] [src:unix-se-port]

When a service reports `Address already in use` or refuses external clients, `sudo ss -tulnp | grep :8080` (or `sudo lsof -i :8080`) identifies the listening process holding the port. Once the socket is open, test the application protocol directly from the shell with `curl -Iv https://example.com` (verbose TLS and response headers) or `curl -fsS http://127.0.0.1:8080/health` inside health-check scripts. [src:man-curl] [src:man-ss]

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

TCP failure symptoms point toward different causes to verify: `Connection refused` (`RST`) typically indicates packets reached the host (with the firewall permitting them) and no process is listening on that IP and port, though an explicit firewall reject rule can also send `RST`, while a timeout commonly points to packets being dropped by a firewall or routing blackhole. [src:man-ss] Comparing `ss -tulnp` locally with `curl -Iv` locally versus remotely separates socket binding issues from network filtering and HTTP or TLS errors. [src:man-curl]

## The rule

Run `sudo ss -tulnp` (with `sudo` so PIDs are visible) to verify both the **bind address** (`127.0.0.1` vs `0.0.0.0`) and owning PID, and use `curl -fsS` in automation so `curl` normally returns exit code `22` for HTTP 4xx and 5xx responses (with exceptions possible during authentication, such as certain `401` or `407` responses). [src:man-ss] [src:man-curl]

## How to do it

1. Run `sudo ss -tulnp` (using `sudo` so `ss` has permission to read other users' socket-to-PID metadata under `/proc`) and inspect the `Local Address` column to distinguish loopback-only (`127.0.0.1`) binds from wildcard (`0.0.0.0` or `[::]`) binds. [src:man-ss]
2. Find the listening process holding a specific port (such as 8080) with `sudo ss -ltnp 'sport = :8080'` or `sudo lsof -nP -iTCP:8080 -sTCP:LISTEN`. [src:man-ss] [src:unix-se-port]
3. Test an endpoint locally before blaming a firewall: `curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/health`. [src:man-curl]
4. Inspect DNS, TCP handshake, TLS certificate dates, and HTTP response headers together with `curl -Iv https://example.com`. [src:man-curl]
5. Combine `-f`, `-s`, and `-S` in Bash health-check scripts (`curl -fsS http://127.0.0.1:8080/health`) to suppress progress meters while printing error messages on stderr and flagging HTTP failures. [src:man-curl]

## Worked example

```quarry-example
- id: linux/networking-ssh-and-hardening/sockets-ports-and-http-triage/find-port-owner-and-curl
  title: Identify the PID bound to port 8080 and probe its HTTP status with curl
  code: |-
    sudo ss -tulnp | grep -E 'Netid|:22|:8080'
    curl -fsSI http://127.0.0.1:8080/health
  stdin: ""
  output: |
    Netid State  Recv-Q Send-Q Local Address:Port  Peer Address:Port Process
    tcp   LISTEN 0      128          0.0.0.0:22          0.0.0.0:*    users:(("sshd",pid=912,fd=3))
    tcp   LISTEN 0      128        127.0.0.1:8080        0.0.0.0:*    users:(("node",pid=2410,fd=19))
    HTTP/1.1 200 OK
    Content-Type: application/json
    Content-Length: 15
  text: On a host where `sshd` (PID 912) binds `0.0.0.0:22` and `node` (PID 2410) binds `127.0.0.1:8080`, `ss -tulnp` shows both listening sockets and their PIDs, and `curl -fsSI` receives `HTTP/1.1 200 OK` from the loopback health endpoint. [src:man-ss] [src:man-curl]
```

## Trace

```quarry-trace
caption: Distinguish common socket and HTTP failure symptoms [src:man-ss] [src:man-curl]
columns:
- Symptom
- Likely cause
- First verification command
rows:
- cells:
  - '`Address already in use`'
  - Another socket is already bound to or listening on that port
  - '`sudo ss -ltnp ''sport = :PORT''`'
  text: Lists TCP listeners on the specified port and shows their PIDs when available; a socket that is bound without listening can also cause this error. [src:man-ss] [src:unix-se-port]
- cells:
  - Works on `127.0.0.1`, refused remotely
  - App bound to `127.0.0.1` instead of `0.0.0.0`
  - '`sudo ss -tulnp` (check Local Address)'
  text: A listener bound to `127.0.0.1` cannot accept connections addressed to the host's external IP; if no listener matches and the firewall permits the packet, the kernel normally sends the TCP reset (`RST`). [src:man-ss]
- cells:
  - Connection hangs until timeout
  - Firewall dropping packets or routing blackhole
  - '`sudo nft list ruleset` or `sudo ufw status`'
  text: Firewalls configured to DROP send no TCP `RST`, producing a silent hang until timeout. [src:man-ss]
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
  why: A blank `Process` column under an unprivileged `ss -tulnp` indicates missing `/proc` inspection permissions rather than an orphaned socket; running with `sudo` reveals the owning daemon PID (such as `nginx` or `sshd`) for `Address already in use` triage.
  cite: man-ss
- id: linux/networking-ssh-and-hardening/sockets-ports-and-http-triage/loopback-vs-wildcard-bind
  q: A service startup fails with `Address already in use` on port `8080`, and `sudo ss -ltnp 'sport = :8080'` shows `tcp LISTEN 0 128 127.0.0.1:8080 0.0.0.0:* users:(("node",pid=2410,fd=19))`. Which process holds the port, which clients can connect to it, and what equivalent `lsof` command lists only TCP listeners on port `8080`?
  a: PID `2410` (`node`, file descriptor `19`) holds port `8080`, and because `Local Address:Port` is `127.0.0.1:8080`, only clients on the same machine can connect over loopback. The equivalent `lsof` command is `sudo lsof -nP -iTCP:8080 -sTCP:LISTEN`.
  why: Filtering `ss` with `'sport = :8080'` (or `lsof` with `-iTCP:8080 -sTCP:LISTEN`) isolates the exact process, file descriptor, and bind address causing the conflict without listing unrelated sockets.
  cite: unix-se-port
- id: linux/networking-ssh-and-hardening/sockets-ports-and-http-triage/curl-fail-flag
  q: A cron health check runs `curl -s http://127.0.0.1:8080/health` and logs success even though the endpoint returned `503 Service Unavailable`. How do `-f` and `-S` change that behavior, and what exception still exists for `-f`?
  a: Adding `-f` (`--fail`) makes ordinary HTTP errors such as `404`, `500`, and `503` return exit code `22` instead of `0`, and `-S` prints the error message while `-s` keeps progress output quiet. However, some authentication-related `401` or `407` responses can slip through `--fail`.
  why: Because an HTTP error status alone does not make an otherwise successful plain `curl` transfer return a non-zero exit code, shell checks and `cron` jobs need `-fsS` (or an explicit `-w '%{http_code}'` check) so a `503` response does not pass an `if curl ...` check silently.
  cite: man-curl
```
