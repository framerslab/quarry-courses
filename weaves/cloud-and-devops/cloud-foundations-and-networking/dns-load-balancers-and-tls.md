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
    title: 'AWS Well-Architected Framework: REL02-BP01 Use highly available network connectivity for your workload public endpoints'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel02-bp01.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: rfc-8446
    publisher: IETF
    title: 'RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3'
    url: https://datatracker.ietf.org/doc/html/rfc8446
    accessed: "2026-12-09"
  - id: google-sre
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering, chapter 19: Load Balancing at the Frontend'
    url: https://sre.google/sre-book/load-balancing-frontend/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
    section: Load Balancing Using DNS
  - id: aws-route53-concepts
    publisher: Amazon Web Services
    title: 'Amazon Route 53 Developer Guide: Amazon Route 53 concepts'
    url: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/route-53-concepts.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-route53-alias
    publisher: Amazon Web Services
    title: 'Amazon Route 53 Developer Guide: Choosing between alias and non-alias records'
    url: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-route53-best-practices
    publisher: Amazon Web Services
    title: 'Amazon Route 53 Developer Guide: Best practices for Amazon Route 53 DNS'
    url: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/best-practices-dns.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-route53-common-values
    publisher: Amazon Web Services
    title: 'Amazon Route 53 Developer Guide: Values that are common for all routing policies'
    url: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-values-shared.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-elb-how-it-works
    publisher: Amazon Web Services
    title: 'Elastic Load Balancing User Guide: How Elastic Load Balancing works'
    url: https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-vpc-private-servers
    publisher: Amazon Web Services
    title: 'Amazon VPC User Guide: Example: VPC with servers in private subnets and NAT'
    url: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-alb
    publisher: Amazon Web Services
    title: 'Application Load Balancers: What is an Application Load Balancer?'
    url: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-nlb
    publisher: Amazon Web Services
    title: 'Network Load Balancers: What is a Network Load Balancer?'
    url: https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: haproxy-intro
    publisher: HAProxy
    title: 'HAProxy Starter Guide, version 3.0: Quick introduction to load balancing and load balancers'
    url: https://docs.haproxy.org/3.0/intro.html#2
    accessed: "2026-12-24"
    license: GPL-2.0
  - id: aws-alb-health-checks
    publisher: Amazon Web Services
    title: 'Application Load Balancers: Health checks for Application Load Balancer target groups'
    url: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-alb-target-groups
    publisher: Amazon Web Services
    title: 'Application Load Balancers: Target groups for your Application Load Balancers'
    url: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-alb-https-listener
    publisher: Amazon Web Services
    title: 'Application Load Balancers: Create an HTTPS listener for your Application Load Balancer'
    url: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-https-listener.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-sec09-bp02
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: SEC09-BP02 Enforce encryption in transit'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/sec09-bp02.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-ec2-ip-addressing
    publisher: Amazon Web Services
    title: 'Amazon EC2 User Guide: Amazon EC2 instance IP addressing'
    url: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-instance-addressing.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: letsencrypt-integration
    publisher: Let's Encrypt
    title: Integration Guide
    url: https://letsencrypt.org/docs/integration-guide/
    accessed: "2026-12-24"
    license: All rights reserved
    section: When to Renew
  - id: nats-encryption
    publisher: NATS
    title: 'NATS Documentation: Encryption & TLS'
    url: https://docs.nats.io/learn/security/encryption
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-builders-health-checks
    publisher: Amazon Web Services
    title: 'The Amazon Builders'' Library: Implementing health checks'
    url: https://builder.aws.com/content/3Ev53O39izHCtWLzp4XU6t8PC1O/implementing-health-checks
    accessed: "2026-12-24"
    license: All rights reserved
  - id: letsencrypt-challenges
    publisher: Let's Encrypt
    title: Challenge Types
    url: https://letsencrypt.org/docs/challenge-types/
    accessed: "2026-12-28"
    license: All rights reserved
    section: DNS-01 challenge
---

# DNS, load balancers and TLS

## In plain words

DNS translates human-readable domain names into IP addresses or aliases, load balancers distribute connections across healthy backend instances, and TLS encrypts traffic in transit while authenticating the server's identity. [src:aws-route53-concepts] [src:aws-elb-how-it-works] [src:rfc-8446] Each layer is configured and monitored separately.

DNS records map names to targets with a Time to Live (TTL) in seconds that sets how long a resolver normally caches the answer. [src:aws-route53-concepts] An A record points to an IPv4 address, an AAAA record points to IPv6, and a CNAME or cloud alias points to another hostname such as a load balancer endpoint. [src:aws-route53-concepts] [src:aws-route53-alias] When a TTL is lowered ahead of a planned record change, previously cached entries normally expire after the old TTL elapses and resolvers cache later responses for the shorter TTL, though some caches keep older answers longer. [src:aws-route53-concepts] [src:aws-route53-best-practices] [src:google-sre]

Public load balancers sit in public subnets with an internet gateway route while forwarding traffic over private addresses to backends in private subnets. [src:aws-vpc-private-servers] [src:aws-elb-how-it-works] Layer 4 (transport) load balancers forward connections using IP addresses and TCP or UDP ports without parsing HTTP payloads, whereas Layer 7 (application) load balancers inspect HTTP headers, paths, and hostnames and run HTTP health checks so that a target marked unhealthy normally receives no new requests. [src:aws-nlb] [src:haproxy-intro] [src:aws-alb-health-checks] In a full TLS 1.3 handshake, public-key cryptography authenticates the server and lets both sides agree on a shared secret. They derive symmetric traffic keys from that secret, and an AEAD cipher such as AES-GCM or ChaCha20-Poly1305 uses those keys to encrypt and authenticate application records. [src:rfc-8446]

## Picture

```quarry-visual
caption: Clients resolve DNS, complete the TLS handshake at the load balancer, and receive responses from healthy backends. [src:aws-elb-how-it-works] [src:aws-alb-https-listener]
alt: 'Sequence diagram with four participants: Client, DNS, L7 LB, and App. Client queries DNS, receives an A or AAAA load balancer IP answer with an illustrative 60-second TTL, completes a TLS 1.3 handshake with L7 LB, sends HTTPS GET /orders to L7 LB, L7 LB forwards HTTP /orders to App, App returns an illustrative HTTP 200 OK to L7 LB, and L7 LB returns 200 OK over TLS to Client.'
text: Terminating TLS at the Layer 7 load balancer places server certificates on the load balancer rather than on each backend instance and allows path-based routing and HTTP health checks, while traffic to backends can optionally be re-encrypted. [src:aws-alb-https-listener] [src:aws-alb] [src:aws-alb-target-groups]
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
        C->>L: TLS 1.3 ClientHello
        L-->>C: ServerHello to Finished (with cert)
        C->>L: Finished
        C->>L: HTTPS GET /orders
        L->>A: Forward HTTP /orders
        A-->>L: 200 OK
        L-->>C: 200 OK (TLS)
    title: DNS, TLS termination, and LB flow
  alt: Sequence diagram showing Client looking up DNS, receiving an A or AAAA load balancer IP with an illustrative 60s TTL, completing a TLS 1.3 handshake with L7 LB, sending HTTPS GET /orders to L7 LB, L7 LB forwarding HTTP /orders to App, App returning 200 OK to L7 LB, and L7 LB returning 200 OK over TLS to Client.
```

![Sequence diagram showing Client looking up DNS, receiving an A or AAAA load balancer IP with an illustrative 60s TTL, completing a TLS 1.3 handshake with L7 LB, sending HTTPS GET /orders to L7 LB, L7 LB forwarding HTTP /orders to App, App returning 200 OK to L7 LB, and L7 LB returning 200 OK over TLS to Client.](./assets/diagrams/dns-load-balancers-and-tls-picture-1.svg)

## Why it works

Hard-coding a single server IP into clients sends requests to an unreachable address when that server is replaced or assigned a new IP. [src:aws-well-architected] [src:aws-ec2-ip-addressing] Pointing DNS at a load balancer routes client connections through a stable hostname to active backends, and an automated certificate client requests and installs renewed TLS certificates on a schedule, while expiry monitoring warns when a certificate nears its end without a new one. [src:aws-elb-how-it-works] [src:letsencrypt-integration] [src:aws-sec09-bp02]

## The rule

Point DNS names at load balancer aliases rather than individual instance IPs, configure readiness health checks with connection draining, and configure TLS 1.3 support with automated issuance and renewal of the load balancer's server certificate. [src:aws-well-architected] [src:aws-alb-target-groups] [src:aws-sec09-bp02]

## How to do it

1. Choose a Layer 7 load balancer when routing requires HTTP path, hostname, or header inspection, or a Layer 4 load balancer for non-HTTP TCP or UDP transport forwarding. [src:aws-alb] [src:aws-nlb]
2. Configure an active health check endpoint such as GET /healthz with explicit thresholds and a deregistration delay window during which the load balancer drains in-flight requests on planned target removal. [src:aws-alb-health-checks] [src:aws-alb-target-groups]
3. On a Layer 7 load balancer, attach a TLS certificate, issued through ACME or by a cloud certificate manager, to the port 443 HTTPS listener and redirect port 80 to 443. Choose DNS validation for the certificate, since it works before the domain points to the load balancer. [src:aws-alb-https-listener] [src:letsencrypt-challenges]
4. Once the listener, certificate, and healthy backend pool are active, publish a record that points your service domain to the load balancer DNS name: a CNAME for a subdomain, or your DNS service's alias record, which also works at the top of the zone. Use a practical TTL such as 60 to 300 seconds where your DNS service lets you set one. [src:aws-route53-alias] [src:aws-route53-best-practices] [src:aws-route53-common-values]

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
  text: This valid declarative YAML emits no runtime output. Its keys belong to no particular provider. It declares a DNS alias pointing to the load balancer hostname, an HTTP-to-HTTPS redirect on port 80, a TLS 1.3 minimum on port 443 with automated initial certificate provisioning via ACME/managed issuance and automated renewal, HTTPS backends on port 8443, health probes to /healthz every 10 seconds with an unhealthy threshold of two consecutive failures, and a 30-second deregistration delay. The health_check.checks field specifies that /healthz verifies the instance's own local HTTP listener and loaded application configuration without querying downstream databases; actual failure detection time depends on when an outage begins and how long each probe takes to fail.
```

## Trace

```quarry-trace
caption: 'Four edge scenarios: a long DNS TTL before a cutover, L4 against L7 routing, a health check that passes although the app is broken, and an expired TLS certificate.'
columns:
- Scenario
- Edge mechanism
- Result for clients
rows:
- cells:
  - DNS TTL set to 86400s
  - "86,400s is 24h max cache TTL for this record"
  - Old answers can last about 24 hours, longer in some caches
  text: A resolver that cached the record shortly before the cutover can keep the old answer for almost a whole day. Lower the TTL at least 24 hours before, so that the old entries run out first. [src:aws-route53-best-practices]
- cells:
  - L4 vs L7 routing
  - L7 reads HTTP path/host
  - Routes /api and /static to separate pools
  text: A Layer 4 balancer does not look at the path, so it can also carry protocols other than HTTP. [src:aws-nlb] [src:aws-alb] [src:haproxy-intro]
- cells:
  - Health check hits / (if static page)
  - Passes independently of app readiness
  - LB can keep routing to broken app
  text: A path that runs the app's own startup and configuration checks can catch faults that a static page hides, and the balancer then normally sends new traffic to the other instances. [src:aws-builders-health-checks]
- cells:
  - TLS cert expires
  - Client validates and rejects cert
  - New handshakes that validate the expired certificate fail; resumed and established connections can go on [src:rfc-8446]
  text: Users who connected before the expiry may notice nothing, so a new visitor can be the first to meet the error. [src:rfc-8446] [src:nats-encryption] Renew on a schedule, and set an alert for a certificate that nears its end without a new one. [src:letsencrypt-integration] [src:aws-sec09-bp02]
```

## The trap

Making a load balancer's /healthz endpoint query a downstream database can cause every instance to fail consecutive health checks simultaneously during a database outage, leading the load balancer to mark the entire backend pool unhealthy. Keep load balancer health checks focused on the instance's own ability to handle requests. [src:aws-builders-health-checks] [src:aws-alb-health-checks]

## Quick checks

```quarry-quick
- id: cloud-and-devops/cloud-foundations-and-networking/dns-load-balancers-and-tls/qc-l4-vs-l7
  q: You need one domain endpoint to send /billing requests to the billing service and /search requests to the search service. Which load balancer layer is required?
  a: A Layer 7 (application) load balancer.
  why: URL paths live inside the HTTP application layer, which a Layer 4 load balancer does not parse.
  cite: aws-alb
- id: cloud-and-devops/cloud-foundations-and-networking/dns-load-balancers-and-tls/qc-dns-ttl
  q: Engineers lower a record's TTL from 3600 seconds to 60 seconds. Once every authoritative server returns the new TTL, they wait an hour and then change the target load balancer. What happens in DNS resolver caches?
  a: Entries cached under the 3600-second TTL normally expire before the target change, and later lookups are cached for at most 60 seconds, though some caches keep older answers longer.
  why: Changing TTL at the exact moment of migration does not flush resolvers that already cached the old 3600-second record.
  cite: aws-route53-best-practices
- id: cloud-and-devops/cloud-foundations-and-networking/dns-load-balancers-and-tls/qc-tls-handshake
  q: In a full TLS 1.3 handshake, what does public-key cryptography do, and what protects the HTTP data afterward?
  a: Public-key cryptography authenticates the server and lets both sides agree on a shared secret. A symmetric AEAD cipher, with keys derived from that secret, then encrypts and authenticates application records.
  why: Key agreement gives the client and the server the same symmetric keys over an open network without ever sending those keys.
  cite: rfc-8446
```
