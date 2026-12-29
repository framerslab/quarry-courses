---
id: d8e3852b-5933-5a2c-9c9e-ec9d70be0f5a
slug: interfaces-routing-and-dns
title: Interfaces, routing, and DNS tools
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/networking-ssh-and-hardening/interfaces-routing-and-dns
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: man-ip
    publisher: Linux man-pages Project (man7.org)
    title: 'ip(8): show / manipulate routing, network devices, interfaces and tunnels'
    url: https://man7.org/linux/man-pages/man8/ip.8.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: man-dig
    publisher: ISC / Linux man-pages
    title: 'dig(1): DNS lookup utility'
    url: https://man7.org/linux/man-pages/man1/dig.1.html
    accessed: "2026-12-09"
    license: MPL-2.0
  - id: debian-net
    publisher: Raphael Hertzog & Roland Mas / Debian Project
    title: 'The Debian Administrator''s Handbook: Network Configuration'
    url: https://www.debian.org/doc/manuals/debian-handbook/
    accessed: "2026-12-09"
    license: GPLv2+ / CC BY-SA 3.0
---

# Interfaces, routing, and DNS tools

## In plain words

Every networked Linux host moves packets through three foundational layers: **network interfaces** carrying IP/CIDR addresses (`ip addr`, `ip link`), a kernel **routing table** sending non-local traffic to a default gateway (`ip route`), and **name resolution** turning hostnames into IP addresses via `/etc/hosts` and DNS resolvers (`dig`, `resolvectl`). Together with `ping` and `traceroute`, these tools diagnose connectivity from bottom to top. [src:man-ip] [src:debian-net]

Modern Linux uses the `iproute2` suite (`ip`) instead of deprecated `ifconfig` and `route`. `ip -br addr` gives a compact table of every interface (`lo` loopback `127.0.0.1/8`, Ethernet `eth0`/`enp...`, Wi-Fi `wlan0`), its link state (`UP`/`DOWN`), and its IPv4/IPv6 CIDR addresses. `ip route` displays directly connected subnets plus the `default via GATEWAY dev IFACE` entry used to reach the wider internet. [src:man-ip]

When a program looks up a hostname, `/etc/nsswitch.conf` typically checks local overrides in `/etc/hosts` first and then queries the DNS servers listed in `/etc/resolv.conf` (often managed by `systemd-resolved`). Use `dig +short example.com A` to test DNS directly, `ping -c 4 1.1.1.1` (or `ping -c 4 <destination-IP>`) to test IP reachability and round-trip latency, and `traceroute` (or `mtr`) to display intermediate router hops and round-trip times along the path (a silent hop does not by itself prove packet loss, because routers can ignore or rate-limit probe replies). [src:man-dig] [src:debian-net]

## Picture

```quarry-visual
caption: The configured host lookup order determines whether `/etc/hosts` is checked before DNS, and the kernel uses the selected route to decide whether to send the packet through a gateway (address shown is illustrative). [src:debian-net]
alt: 'A sequence diagram: Host checks /etc/hosts according to host lookup order (Miss), queries DNS Resolver for an A record (returns an illustrative address 198.51.100.10), and sends the packet along the selected route through Gateway. [src:debian-net]'
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant C as Host
        participant H as /etc/hosts
        participant D as DNS Resolver
        participant R as Gateway
        C->>H: Lookup name (per nsswitch)
        H-->>C: Miss
        C->>D: Query A record
        D-->>C: 198.51.100.10 (illustrative)
        C->>R: Selected route
    title: Linux name lookup and packet routing
  alt: Sequence diagram of Linux name lookup and packet routing [src:debian-net].
```

![Sequence diagram of Linux name lookup and packet routing.](./assets/diagrams/interfaces-routing-and-dns-picture-1.svg)

## Why it works

Testing raw IP reachability (`ping -c 4 1.1.1.1`) separately from name lookups (`dig example.com` for DNS directly and `getent ahosts example.com` for NSS including `/etc/hosts`) separates name-resolution problems (DNS resolvers, `/etc/hosts`, or other NSS sources) from routing or packet-filtering issues. [src:debian-net] Checking `ip route get DESTINATION` asks the Linux kernel which exact interface and next-hop gateway a packet will use. [src:man-ip]

## The rule

Diagnose network issues bottom-up: link and IP (`ip -br addr`) -> gateway route (`ip route`) -> raw IP ping (`ping -c 3 <destination-IP>`) -> DNS lookup (`dig`), and use `iproute2` (`ip`) over legacy `ifconfig`. [src:man-ip] [src:man-dig]

## How to do it

1. Inspect interface link states and IP/CIDR addresses with `ip -br -c addr`. [src:man-ip]
2. Check the default gateway and see which route the kernel picks for a destination with `ip route` and `ip route get 1.1.1.1`. [src:man-ip]
3. Test raw IP reachability with a small probe count such as `ping -c 3 1.1.1.1` (or `-c 4`) and inspect path hops with `traceroute -n 1.1.1.1`. [src:debian-net]
4. Query an address record and inspect its TTL and responding server with `dig example.com A` (use `dig example.com NS` for authoritative nameservers, or `dig +short example.com A` for a concise answer without TTLs). Test an alternate resolver with `dig @1.1.1.1 example.com A`: if the alternate resolver succeeds while the host's configured resolver fails, the issue points to the local resolver rather than the domain (whereas failure across multiple resolvers points upstream). [src:man-dig]
5. Check effective local resolver settings via `resolvectl status` or `cat /etc/resolv.conf`, and inspect `/etc/hosts` for static overrides. [src:debian-net]

## Worked example

```quarry-example
- id: linux/networking-ssh-and-hardening/interfaces-routing-and-dns/bottom-up-net-check
  title: Run a bottom-up interface, route, ping, and DNS verification (illustrative lab output)
  code: |-
    ip -br addr
    ip route show default
    ping -c 3 -W 2 192.0.2.1
    dig +short @192.0.2.53 app.example.test A
  stdin: ""
  output: |
    lo               UNKNOWN        127.0.0.1/8 ::1/128
    eth0             UP             192.0.2.25/24
    default via 192.0.2.1 dev eth0 proto dhcp src 192.0.2.25 metric 100
    PING 192.0.2.1 (192.0.2.1) 56(84) bytes of data.
    64 bytes from 192.0.2.1: icmp_seq=1 ttl=64 time=0.400 ms
    64 bytes from 192.0.2.1: icmp_seq=2 ttl=64 time=0.420 ms
    64 bytes from 192.0.2.1: icmp_seq=3 ttl=64 time=0.440 ms

    --- 192.0.2.1 ping statistics ---
    3 packets transmitted, 3 received, 0% packet loss, time 2002ms
    rtt min/avg/max/mdev = 0.400/0.420/0.440/0.016 ms
    198.51.100.10
  text: In this illustrative lab transcript using RFC 5737 documentation IP ranges and a `.test` domain (actual interface names, routes, latencies, and answers depend on the host and resolver), `ip -br addr` confirms `eth0` is `UP` with `192.0.2.25/24`, `ip route` displays the default gateway `192.0.2.1`, `ping -c 3` prints three replies confirming gateway reachability, and `dig +short @192.0.2.53 app.example.test A` queries the lab resolver and returns the illustrative A record `198.51.100.10`. [src:man-ip] [src:man-dig]
```

## Trace

```quarry-trace
caption: Interpret four diagnostic network probes across link, routing, and name resolution [src:debian-net]
columns:
- Probe
- Result
- Diagnosis
rows:
- cells:
  - '`ip -br addr`'
  - '`eth0 DOWN` or no IP'
  - A `DOWN` interface may be administratively disabled or lack link carrier; a missing IP address may result from failed DHCP or missing static configuration [src:man-ip]
  text: Ordinary IP connectivity requires a usable interface and IP configuration; an interface can carry IP traffic while its reported operational state is `UNKNOWN`. [src:man-ip]
- cells:
  - '`ping -c 2 GATEWAY`'
  - Passes, but `ping 1.1.1.1` fails
  - Possible missing route, local or upstream filtering, upstream routing or NAT problem, or a destination that does not answer ICMP [src:debian-net]
  text: A failed ping alone does not establish that all IP connectivity is broken; inspect `ip route` for a `default via ...` line, test another destination or TCP port, and check local and upstream firewall rules. [src:man-ip] [src:debian-net]
- cells:
  - '`ping 1.1.1.1` vs `ping example.com`'
  - IP works, hostname fails
  - Possible DNS resolver failure, stale `/etc/hosts` entry, or an unreachable target IP that does not answer ICMP [src:man-dig]
  text: Pinging `1.1.1.1` only tests reachability to `1.1.1.1`; first verify whether `example.com` resolves (`getent ahosts example.com`, `dig example.com`, and `dig @1.1.1.1 example.com` alongside `/etc/resolv.conf` and `resolvectl status`), then test the returned address directly (which may be unreachable or ignore ICMP). [src:man-dig] [src:debian-net]
- cells:
  - '`dig example.com` vs `getent hosts example.com`'
  - '`dig` returns new IP, `getent` returns old IP'
  - Possible stale `/etc/hosts` entry (one cause; NSS can also return a different address via another configured source or cache) [src:man-dig]
  text: '`dig` queries DNS directly without consulting `/etc/hosts`, whereas `getent` follows `/etc/nsswitch.conf` and can return a different address from `/etc/hosts`, another configured NSS module, or a local name-service cache. [src:man-dig] [src:debian-net]'
```

## The trap

Editing `/etc/resolv.conf` directly on an Ubuntu, Fedora, or Debian host running `systemd-resolved` or NetworkManager gets overwritten on the next DHCP renewal or reboot (inspect with `ls -l /etc/resolv.conf`, which is often a symlink to `/run/systemd/resolve/stub-resolv.conf`). Configure persistent DNS servers through the active network manager or `systemd-resolved` rather than hand-editing the generated file. [src:debian-net]

## Quick checks

```quarry-quick
- id: linux/networking-ssh-and-hardening/interfaces-routing-and-dns/ip-works-dns-fails
  q: '`ping -c 2 1.1.1.1` succeeds with 0% loss, yet `curl https://example.com` fails with `Could not resolve host`. Which layer is broken?'
  a: Hostname resolution is failing while IP connectivity to `1.1.1.1` succeeds. Because system name resolution depends on NSS (`/etc/nsswitch.conf`), `/etc/hosts`, and configured DNS resolvers, check `getent ahosts example.com`, `dig example.com`, `resolvectl status`, and `/etc/resolv.conf` to determine whether NSS, `/etc/hosts`, or DNS is the cause.
  why: Successful raw IP pings confirm that the interface and the kernel's selected route to `1.1.1.1` can pass traffic, narrowing the failure to name resolution before isolating DNS from NSS configuration.
  cite: debian-net
- id: linux/networking-ssh-and-hardening/interfaces-routing-and-dns/dig-ignores-etc-hosts
  q: Why can `dig api.internal` return a different IP than `curl http://api.internal` on the same Linux host?
  a: '`dig` sends a DNS query directly without consulting `/etc/hosts` itself, whereas a `curl` build using the system resolver resolves names through NSS according to `/etc/nsswitch.conf` (which commonly checks `/etc/hosts` before DNS).'
  why: Because NSS lookup order is configurable in `/etc/nsswitch.conf` and `curl`'s resolver depends on its build and settings, run `getent ahosts api.internal` to check system NSS resolution.
  cite: man-dig
- id: linux/networking-ssh-and-hardening/interfaces-routing-and-dns/ip-route-get
  q: Which `iproute2` command shows the exact interface and next-hop gateway the kernel selects to reach `10.20.30.40`?
  a: '`ip route get 10.20.30.40`.'
  why: It queries the kernel's live routing table directly, resolving overlapping CIDR prefixes and metrics.
  cite: man-ip
```
