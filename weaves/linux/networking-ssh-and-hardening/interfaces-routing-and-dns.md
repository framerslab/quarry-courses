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
    publisher: Internet Systems Consortium, Debian Manpages
    title: 'dig(1): DNS lookup utility'
    url: https://manpages.debian.org/bookworm/bind9-dnsutils/dig.1.en.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: debian-net
    publisher: Raphael Hertzog & Roland Mas / Debian Project
    title: 'The Debian Administrator''s Handbook: 8.3 Setting the Hostname and Configuring the Name Service'
    url: https://www.debian.org/doc/manuals/debian-handbook/sect.hostname-name-service.en.html
    accessed: "2026-12-24"
    license: GPLv2+ / CC BY-SA 3.0
    section: "8.3.1 Name Resolution"
  - id: man-ip-route
    publisher: Linux man-pages online, man7.org
    title: 'ip-route(8): routing table management'
    url: https://man7.org/linux/man-pages/man8/ip-route.8.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: linux-audit-ip
    publisher: Linux Audit (Michael Boelen)
    title: ip cheat sheet
    url: https://linux-audit.com/cheat-sheets/ip/
    accessed: "2026-12-24"
    license: All rights reserved
    section: Brief output
  - id: debian-ref
    publisher: Osamu Aoki / Debian Project
    title: 'Debian Reference, chapter 5: Network setup'
    url: https://www.debian.org/doc/manuals/debian-reference/ch05.en.html
    accessed: "2026-12-24"
    license: GPL
    section: "5.5 The low level network configuration"
  - id: arch-net
    publisher: ArchWiki
    title: Network configuration
    url: https://wiki.archlinux.org/title/Network_configuration
    accessed: "2026-12-24"
    license: GFDL 1.3 or later
  - id: arch-wireless
    publisher: ArchWiki
    title: Network configuration/Wireless
    url: https://wiki.archlinux.org/title/Network_configuration/Wireless
    accessed: "2026-12-25"
    license: GFDL 1.3 or later
  - id: arch-dns
    publisher: ArchWiki
    title: Domain name resolution
    url: https://wiki.archlinux.org/title/Domain_name_resolution
    accessed: "2026-12-24"
    license: GFDL 1.3 or later
  - id: ubuntu-net
    publisher: Canonical, Ubuntu Server documentation
    title: Configuring networks
    url: https://ubuntu.com/server/docs/explanation/networking/configuring-networks/
    accessed: "2026-12-25"
    license: All rights reserved
  - id: man-ping
    publisher: Linux man-pages online, man7.org
    title: 'ping(8): send ICMP ECHO_REQUEST to network hosts'
    url: https://man7.org/linux/man-pages/man8/ping.8.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: man-traceroute
    publisher: Linux man-pages online, man7.org
    title: 'traceroute(8): print the route packets trace to network host'
    url: https://man7.org/linux/man-pages/man8/traceroute.8.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: linux-audit-dig
    publisher: Linux Audit (Michael Boelen)
    title: dig cheat sheet
    url: https://linux-audit.com/cheat-sheets/dig/
    accessed: "2026-12-25"
    license: All rights reserved
  - id: man-resolvectl
    publisher: Linux man-pages online, man7.org
    title: 'resolvectl(1): resolve domain names and introspect and reconfigure the DNS resolver'
    url: https://man7.org/linux/man-pages/man1/resolvectl.1.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: kernel-operstates
    publisher: The kernel development community
    title: 'Linux networking documentation: Operational States'
    url: https://www.kernel.org/doc/html/latest/networking/operstates.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: fedora-resolved
    publisher: Fedora Project Wiki
    title: Changes/systemd-resolved
    url: https://fedoraproject.org/wiki/Changes/systemd-resolved
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: man-resolved
    publisher: systemd project (man7.org)
    title: 'systemd-resolved.service(8): network name resolution manager'
    url: https://man7.org/linux/man-pages/man8/systemd-resolved.service.8.html
    accessed: "2026-12-29"
    license: LGPL-2.1-or-later
---

# Interfaces, routing, and DNS tools

## In plain words

Reaching a named service from a Linux host depends on three things: **network interfaces** carrying IP/CIDR addresses (`ip addr`, `ip link`), a kernel **routing table** that picks the interface and next hop, with a default gateway for destinations no other route covers (`ip route`), and **name resolution** turning hostnames into IP addresses via `/etc/hosts` and DNS resolvers (`dig`, `resolvectl`). Traffic sent straight to an IP address skips the last one. Together with `ping` and `traceroute`, these tools diagnose connectivity from bottom to top. [src:arch-net] [src:debian-net]

Modern Linux uses the `iproute2` suite (`ip`) instead of deprecated `ifconfig` and `route`. [src:debian-ref] `ip -br addr` gives a compact table of every interface (`lo` loopback `127.0.0.1/8`, Ethernet `eth0`/`enp...`, Wi-Fi `wlan0`), its link state (`UP`/`DOWN`), and its IPv4/IPv6 CIDR addresses. [src:linux-audit-ip] [src:arch-net] [src:arch-wireless] `ip route` displays directly connected subnets plus the `default via GATEWAY dev IFACE` entry used to reach the wider internet. [src:ubuntu-net]

When a program looks up a hostname, `/etc/nsswitch.conf` typically checks local overrides in `/etc/hosts` first and then queries the DNS servers listed in `/etc/resolv.conf` (often managed by `systemd-resolved`). [src:debian-net] [src:ubuntu-net] Use `dig +short example.com A` to ask the configured DNS server, [src:man-dig] `ping -c 4 1.1.1.1` (or `ping -c 4 <destination-IP>`) to test IP reachability and round-trip latency, [src:man-ping] and `traceroute` (or `mtr`) to display intermediate router hops and round-trip times along the path (a silent hop does not by itself prove packet loss, because routers can ignore or rate-limit probe replies). [src:man-traceroute] [src:debian-ref]

## Picture

```quarry-visual
caption: The configured host lookup order determines whether `/etc/hosts` is checked before DNS, and the kernel uses the selected route to decide whether to send the packet through a gateway (address shown is illustrative). [src:debian-net] [src:arch-net]
alt: 'A sequence diagram: Host checks /etc/hosts according to host lookup order (Miss), queries DNS Resolver for an A record (returns an illustrative address 198.51.100.10), and sends the packet along the selected route through Gateway.'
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
  alt: Sequence diagram of Linux name lookup and packet routing.
```

![Sequence diagram of Linux name lookup and packet routing.](./assets/diagrams/interfaces-routing-and-dns-picture-1.svg)

## Why it works

Testing raw IP reachability (`ping -c 4 1.1.1.1`) separately from name lookups (`dig @1.1.1.1 example.com` for one DNS server alone and `getent ahosts example.com` for NSS including `/etc/hosts`) separates name-resolution problems (DNS resolvers, `/etc/hosts`, or other NSS sources) from routing or packet-filtering issues. [src:debian-net] [src:arch-dns] [src:arch-net] Checking `ip route get DESTINATION` asks the Linux kernel which exact interface and next-hop gateway a packet will use. [src:man-ip-route]

## The rule

Diagnose network issues bottom-up: link and IP (`ip -br addr`) -> gateway route (`ip route`) -> raw IP ping (`ping -c 3 <destination-IP>`) -> DNS lookup (`dig`), [src:arch-net] and use `iproute2` (`ip`) over legacy `ifconfig`. [src:debian-ref]

## How to do it

1. Inspect interface link states and IP/CIDR addresses with `ip -br -c addr`. [src:man-ip] [src:linux-audit-ip]
2. Check the default gateway and see which route the kernel picks for a destination with `ip route` and `ip route get 1.1.1.1`. [src:man-ip-route] [src:ubuntu-net]
3. Test raw IP reachability with a small probe count such as `ping -c 3 1.1.1.1` (or `-c 4`) and inspect path hops with `traceroute -n 1.1.1.1`. [src:man-ping] [src:man-traceroute]
4. Query an address record and inspect its TTL and responding server with `dig example.com A` (use `dig example.com NS` for authoritative nameservers, or `dig +short example.com A` for a concise answer without TTLs). [src:man-dig] [src:linux-audit-dig] Test an alternate resolver with `dig @1.1.1.1 example.com A` [src:linux-audit-dig]: if the alternate resolver succeeds while the host's configured resolver fails, the issue points to the local resolver rather than the domain. If both fail, check first whether either resolver answers at all, because blocked DNS traffic or lost connectivity can look like a broken domain.
5. Check effective local resolver settings via `resolvectl status` or `cat /etc/resolv.conf`, and inspect `/etc/hosts` for static overrides. [src:man-resolvectl] [src:debian-net] Where `systemd-resolved` answers the host's queries, plain `dig` can return an `/etc/hosts` entry too, while `dig @1.1.1.1` does not. [src:man-resolved]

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
  text: In this illustrative lab transcript using sample IP addresses and a `.test` domain (actual interface names, routes, latencies, and answers depend on the host and resolver), `ip -br addr` confirms `eth0` is `UP` with `192.0.2.25/24`, `ip route` displays the default gateway `192.0.2.1`, `ping -c 3` prints three replies confirming gateway reachability, and `dig +short @192.0.2.53 app.example.test A` queries the lab resolver and returns the illustrative A record `198.51.100.10`.
```

## Trace

```quarry-trace
caption: Interpret four diagnostic network probes across link, routing, and name resolution
columns:
- Probe
- Result
- Diagnosis
rows:
- cells:
  - '`ip -br addr`'
  - '`eth0 DOWN` or no IP'
  - A `DOWN` interface may be administratively disabled or lack link carrier; [src:kernel-operstates] a missing IP address may result from failed DHCP or missing static configuration [src:arch-net]
  text: Ordinary IP connectivity requires a usable interface and IP configuration; an interface can carry IP traffic while its reported operational state is `UNKNOWN`. [src:arch-net] [src:kernel-operstates]
- cells:
  - '`ping -c 2 GATEWAY`'
  - Passes, but `ping 1.1.1.1` fails
  - Possible missing route, local or upstream filtering, upstream routing or NAT problem, or a destination that does not answer ICMP [src:arch-net] [src:man-traceroute] [src:debian-ref]
  text: A failed ping alone does not establish that all IP connectivity is broken; inspect `ip route` for a `default via ...` line, test another destination or TCP port, and check local and upstream firewall rules. [src:arch-net] [src:ubuntu-net] [src:man-traceroute]
- cells:
  - '`ping 1.1.1.1` vs `ping example.com`'
  - IP works, hostname fails
  - Possible DNS resolver failure, stale `/etc/hosts` entry, or an unreachable target IP that does not answer ICMP [src:debian-net] [src:arch-net]
  text: Pinging `1.1.1.1` only tests reachability to `1.1.1.1`; first verify whether `example.com` resolves (`getent ahosts example.com`, `dig example.com`, and `dig @1.1.1.1 example.com` alongside `/etc/resolv.conf` and `resolvectl status`), then test the returned address directly (which may be unreachable or ignore ICMP). [src:arch-net] [src:arch-dns] [src:man-resolvectl]
- cells:
  - '`dig @1.1.1.1 example.com A` vs `getent ahostsv4 example.com`'
  - '`dig` returns new IP, `getent` returns old IP'
  - Possible stale `/etc/hosts` entry (one cause; NSS can also return a different address via another configured source or cache) [src:debian-net] [src:arch-dns]
  text: '`dig @1.1.1.1` asks that DNS server directly without consulting `/etc/hosts`, whereas `getent` follows `/etc/nsswitch.conf` and can return a different address from `/etc/hosts`, another configured NSS module, or a local name-service cache. [src:debian-net] [src:arch-dns]'
```

## The trap

Editing `/etc/resolv.conf` directly does not last on a host where `systemd-resolved` or NetworkManager manages that file, as `systemd-resolved` does by default on Ubuntu and Fedora. Inspect it with `ls -l /etc/resolv.conf`: a symlink to `/run/systemd/resolve/stub-resolv.conf` means `systemd-resolved` manages it. [src:debian-net] [src:ubuntu-net] [src:fedora-resolved] Configure persistent DNS servers through the active network manager or `systemd-resolved` rather than hand-editing the generated file. [src:ubuntu-net]

## Quick checks

```quarry-quick
- id: linux/networking-ssh-and-hardening/interfaces-routing-and-dns/ip-works-dns-fails
  q: '`ping -c 2 1.1.1.1` succeeds with 0% loss, yet `curl https://example.com` fails with `Could not resolve host`. Which layer is broken?'
  a: Hostname resolution is failing while IP connectivity to `1.1.1.1` succeeds. Because system name resolution depends on NSS (`/etc/nsswitch.conf`), `/etc/hosts`, and configured DNS resolvers, check `getent ahosts example.com`, `dig example.com`, `resolvectl status`, and `/etc/resolv.conf` to determine whether NSS, `/etc/hosts`, or DNS is the cause.
  why: Successful raw IP pings confirm that the interface and the kernel's selected route to `1.1.1.1` can pass traffic, narrowing the failure to name resolution before isolating DNS from NSS configuration.
  cite: debian-net
- id: linux/networking-ssh-and-hardening/interfaces-routing-and-dns/dig-ignores-etc-hosts
  q: Why can `dig @192.0.2.53 api.internal`, which asks the office DNS server, return a different IP than `curl http://api.internal` uses on the same Linux host?
  a: '`dig` sends its query straight to that DNS server without consulting `/etc/hosts`, whereas a `curl` build using the system resolver resolves names through NSS according to `/etc/nsswitch.conf` (which commonly checks `/etc/hosts` before DNS).'
  why: Because NSS lookup order is configurable in `/etc/nsswitch.conf` and `curl`'s resolver depends on its build and settings, run `getent ahosts api.internal` to check system NSS resolution.
  cite: debian-net
- id: linux/networking-ssh-and-hardening/interfaces-routing-and-dns/ip-route-get
  q: Which `iproute2` command shows the exact interface and next-hop gateway the kernel selects to reach `10.20.30.40`?
  a: '`ip route get 10.20.30.40`.'
  why: It queries the kernel's live routing table directly, resolving overlapping CIDR prefixes and metrics.
  cite: man-ip-route
```
