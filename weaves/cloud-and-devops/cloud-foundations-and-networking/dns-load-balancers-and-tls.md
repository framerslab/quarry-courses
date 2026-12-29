---
id: "2c7c5779-e0d0-5341-a645-6221d7c100ba"
slug: dns-load-balancers-and-tls
title: DNS, load balancers and TLS
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/cloud-foundations-and-networking/dns-load-balancers-and-tls
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: Reliability Pillar'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html
    accessed: "2026-12-09"
  - id: rfc-8446
    publisher: IETF
    title: 'RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3'
    url: https://datatracker.ietf.org/doc/html/rfc8446
    accessed: "2026-12-09"
  - id: google-sre
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering: Load Balancing in the Datacenter'
    url: https://sre.google/sre-book/table-of-contents/
    accessed: "2026-12-09"
---

# DNS, load balancers and TLS

## In plain words

DNS translates human-readable domain names into IP addresses or aliases, load balancers distribute connections across healthy backend instances, and TLS encrypts traffic in transit while authenticating the server's identity. Together they provide name-to-address indirection, health-checked traffic routing across backends, and encrypted transport over public networks, with each layer configured and monitored separately. [src:aws-well-architected] [src:rfc-8446]

DNS records map names to targets with a Time to Live (TTL) in seconds that sets how long a conforming resolver may cache the answer. An A record points to an IPv4 address, an AAAA record points to IPv6, and a CNAME or cloud alias points to another hostname such as a load balancer endpoint. When a TTL is lowered ahead of a planned record change, previously cached entries expire after the old TTL elapses and conforming resolvers cache subsequent responses for the shorter TTL duration, while non-conforming caches can retain older answers. [src:aws-well-architected]

Public load balancers sit in public subnets with an internet gateway route while forwarding traffic over private addresses to backends in private subnets. Layer 4 (transport) load balancers forward connections using IP addresses and TCP or UDP ports without parsing HTTP payloads, whereas Layer 7 (application) load balancers inspect HTTP headers, paths, and hostnames and run HTTP health checks to remove failing targets from rotation. During the TLS 1.3 handshake, public-key cryptography authenticates the server's certificate and performs key agreement to derive a shared session key; afterward, TLS encrypts and authenticates application records with a symmetric AEAD cipher such as AES-GCM or ChaCha20-Poly1305. [src:rfc-8446] [src:google-sre]

## Picture

```quarry-visual
caption: Clients resolve DNS, complete the TLS handshake at the load balancer, and receive responses from healthy backends. [src:rfc-8446]
alt: 'Sequence diagram with four participants: Client, DNS, L7 LB, and App. Client queries DNS, receives an A or AAAA load balancer IP answer with an illustrative 60-second TTL, completes a TLS 1.3 handshake with L7 LB, sends HTTPS GET /orders to L7 LB, L7 LB forwards HTTP /orders to App, App returns an illustrative HTTP 200 OK to L7 LB, and L7 LB returns 200 OK over TLS to Client. [src:rfc-8446] [src:aws-well-architected]'
text: Terminating TLS at the Layer 7 load balancer places server certificates on the load balancer rather than on each backend instance and allows path-based routing and HTTP health checks, while traffic to backends can optionally be re-encrypted. [src:rfc-8446] [src:aws-well-architected]
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant C as Client
        participant D as DNS
        participant L as L7 LB
        participant A as App
        C->>D: Lookup api.shop.test
        D-->>C: A/AAAA lb-ip (illustrative TTL 60s)
        C->>L: TLS 1.3 handshake
        L-->>C: Server cert + TLS ready
        C->>L: HTTPS GET /orders
        L->>A: Forward HTTP /orders
        A-->>L: 200 OK
        L-->>C: 200 OK (TLS)
    title: DNS, TLS termination, and LB flow
  alt: Sequence diagram showing Client looking up DNS, receiving an A or AAAA load balancer IP with an illustrative 60s TTL, completing a TLS 1.3 handshake with L7 LB, sending HTTPS GET /orders to L7 LB, L7 LB forwarding HTTP /orders to App, App returning 200 OK to L7 LB, and L7 LB returning 200 OK over TLS to Client. [src:rfc-8446] [src:aws-well-architected]
```

![Sequence diagram showing Client looking up DNS, receiving an A or AAAA load balancer IP with an illustrative 60s TTL, completing a TLS 1.3 handshake with L7 LB, sending HTTPS GET /orders to L7 LB, L7 LB forwarding HTTP /orders to App, App returning 200 OK to L7 LB, and L7 LB returning 200 OK over TLS to Client.](./assets/diagrams/dns-load-balancers-and-tls-picture-1.svg)

## Why it works

Hard-coding a single server IP into clients sends requests to an unreachable address when that server is replaced or assigned a new IP. Pointing DNS at a load balancer routes client connections through a stable hostname to active backends, and an automated certificate client requests and installs renewed TLS certificates on a schedule while expiry monitoring detects failed renewals. [src:aws-well-architected] [src:rfc-8446]

## The rule

Point DNS names at load balancer aliases rather than individual instance IPs, configure readiness health checks with connection draining, and configure TLS 1.3 support with automated issuance and renewal of the load balancer's server certificate. [src:aws-well-architected] [src:rfc-8446]

## How to do it

1. Choose a Layer 7 load balancer when routing requires HTTP path, hostname, or header inspection, or a Layer 4 load balancer for non-HTTP TCP or UDP transport forwarding. [src:aws-well-architected]
2. Configure an active health check endpoint such as GET /healthz with explicit thresholds and a deregistration delay window during which the load balancer drains in-flight requests on planned target removal. [src:google-sre]
3. Attach a managed TLS certificate (such as ACME or cloud certificate manager) to the port 443 HTTPS listener and redirect port 80 to 443. [src:rfc-8446]
4. Once the listener, certificate, and healthy backend pool are active, publish an ALIAS or CNAME record pointing your service domain to the load balancer DNS name with a practical TTL such as 60 to 300 seconds. [src:aws-well-architected]

## Worked example

```quarry-example
- id: cloud-and-devops/cloud-foundations-and-networking/dns-load-balancers-and-tls/l7-lb-tls-config
  title: DNS record, HTTPS listener with TLS 1.3, and target health check
  code: |-
    dns:
      name: api.harbor.example
      type: ALIAS
      target: lb-prod-19482.us-east-1.elb.example
      ttl_seconds: 60
    load_balancer:
      layer: L7-HTTP
      listeners:
        - port: 80
          action: redirect-301-to-https
        - port: 443
          tls_min_version: "1.3"
          certificate:
            issuance: acme-managed-provisioning
            renewal: automated
      target_group:
        protocol: HTTPS
        port: 8443
        health_check:
          path: /healthz
          checks: [local-http-listener, app-config-loaded]
          interval_sec: 10
          unhealthy_threshold: 2
        deregistration_delay_sec: 30
  stdin: ""
  output: ""
  text: This valid declarative YAML emits no runtime output. It declares a DNS alias pointing to the load balancer hostname, an HTTP-to-HTTPS redirect on port 80, a TLS 1.3 minimum on port 443 with automated initial certificate provisioning via ACME/managed issuance and automated renewal, HTTPS backends on port 8443, health probes to /healthz every 10 seconds with an unhealthy threshold of two consecutive failures, and a 30-second deregistration delay. The health_check.checks field specifies that /healthz verifies the instance's own local HTTP listener and loaded application configuration without querying downstream databases; actual failure detection time depends on when an outage begins and how long each probe takes to fail. [src:rfc-8446] [src:aws-well-architected]
```

## Trace

```quarry-trace
caption: Compare DNS, L4, L7, and TLS behavior across four edge failure scenarios. [src:aws-well-architected] [src:rfc-8446]
columns:
- Scenario
- Edge mechanism
- Result for clients
rows:
- cells:
  - DNS TTL set to 86400s
  - "86,400s is 24h max cache TTL for this record"
  - Cutover can take up to 24 hours to drain
  text: "86,400 seconds is 24 hours; under normal TTL handling, that 24-hour cache limit applies to the record with the stated 86,400-second TTL, so a conforming resolver that cached that record shortly before cutover can retain the old answer for up to 24 hours. [src:aws-well-architected]"
- cells:
  - L4 vs L7 routing
  - L7 reads HTTP path/host
  - Routes /api and /static to separate pools
  text: L4 routing uses network and transport information such as IP addresses, the transport protocol, and ports, whereas routing by URL path or HTTP cookie requires Layer 7 application-layer inspection. [src:aws-well-architected]
- cells:
  - Health check hits / (if static page)
  - Passes independently of app readiness
  - LB can keep routing to broken app
  text: If / serves a static page independently of app readiness, the check can pass while the app is broken and the load balancer can keep sending it traffic. [src:google-sre]
- cells:
  - TLS cert expires
  - Client validates and rejects cert
  - New handshakes that require validation of the expired certificate fail. Resumed connections can succeed, and established connections can continue.
  text: When a server certificate expires, new TLS handshakes that require validation of the expired certificate fail, while resumed connections (such as TLS 1.3 session resumption without re-presenting the server certificate) can succeed and already established connections can continue. Automated renewal jobs request updated certificates on a schedule and still require expiry alerts if validation fails. [src:rfc-8446]
```

## The trap

Making a load balancer's /healthz endpoint query a downstream database can cause every instance to fail consecutive health checks simultaneously during a database outage, leading the load balancer to mark the entire backend pool unhealthy. Keep load balancer health checks focused on the instance's own ability to handle requests. [src:google-sre]

## Quick checks

```quarry-quick
- id: cloud-and-devops/cloud-foundations-and-networking/dns-load-balancers-and-tls/qc-l4-vs-l7
  q: You need one domain endpoint to send /billing requests to the billing service and /search requests to the search service. Which load balancer layer is required?
  a: A Layer 7 (application) load balancer.
  why: URL paths live inside the HTTP application layer; a Layer 4 load balancer only reads IP addresses and TCP or UDP ports.
  cite: aws-well-architected
- id: cloud-and-devops/cloud-foundations-and-networking/dns-load-balancers-and-tls/qc-dns-ttl
  q: What happens to DNS resolver caches when engineers change a record's TTL from 3600 seconds to 60 seconds at least an hour before changing the target load balancer?
  a: Entries cached under the 3600-second TTL expire before the target change, so conforming resolvers cache subsequent lookups for at most 60 seconds.
  why: Changing TTL at the exact moment of migration does not flush resolvers that already cached the old 3600-second record.
  cite: aws-well-architected
- id: cloud-and-devops/cloud-foundations-and-networking/dns-load-balancers-and-tls/qc-tls-handshake
  q: How does TLS 1.3 divide cryptographic work between the handshake and the HTTP payload afterward?
  a: Public-key cryptography authenticates the server's certificate and performs key agreement to derive a shared session key during the handshake, and a symmetric AEAD cipher encrypts and authenticates application records afterward.
  why: TLS 1.3 uses asymmetric cryptography for certificate authentication and key agreement, then switches to a symmetric AEAD cipher such as AES-GCM or ChaCha20-Poly1305 for application data.
  cite: rfc-8446
```
