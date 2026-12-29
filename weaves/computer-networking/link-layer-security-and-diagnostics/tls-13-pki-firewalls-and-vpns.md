---
id: "86c8200c-ef2e-53ba-8ef7-9d99b15065ef"
slug: tls-13-pki-firewalls-and-vpns
title: TLS 1.3, PKI, firewalls, and VPNs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/link-layer-security-and-diagnostics/tls-13-pki-firewalls-and-vpns
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rfc-8446
    publisher: IETF
    title: 'RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3'
    url: https://www.rfc-editor.org/rfc/rfc8446.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: peterson-davie-sec
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: Chapter 8: Network Security'
    url: https://book.systemsapproach.org/security.html
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: kurose-ross-ch8
    publisher: Pearson
    title: 'Computer Networking: A Top-Down Approach (8th Edition): Chapter 8: Security in Computer Networks'
    url: https://www.pearson.com/en-us/subject-catalog/p/computer-networking/P200000003334/9780136681557
    accessed: "2026-12-09"
    license: All rights reserved
---

# TLS 1.3, PKI, firewalls, and VPNs

## In plain words

**TLS 1.3 (RFC 8446)** secures internet traffic such as **HTTPS** in a single round trip by combining ephemeral **ECDHE** key exchange (providing forward secrecy), **X.509 PKI certificates** (proving server identity via trusted Certificate Authorities), and **AEAD** symmetric encryption (providing confidentiality and authenticated integrity that detects modification). At network edges, **stateless and stateful firewalls** filter packets while **VPNs** wrap entire IP packets inside encrypted tunnels. [src:rfc-8446] [src:peterson-davie-sec]

Because public-key encryption is computationally slower than symmetric ciphers, TLS uses public-key cryptography solely during the handshake to authenticate the server and derive fresh symmetric session keys, then encrypts all bulk data with fast AEAD ciphers (AES-GCM or ChaCha20-Poly1305). In **TLS 1.3**, the client sends `ClientHello` **along with its ephemeral `key_share`** on flight 1; the server replies in one RTT with `ServerHello`, its own `key_share`, and (already encrypted) its **X.509 certificate chain**, a **`CertificateVerify`** digital signature made with its private key, and `Finished`. The browser walks the certificate chain up to a pre-installed **Root CA**, checks the hostname (`SAN`) and validity dates, and verifies the signature before sending `Finished` plus the encrypted `HTTP GET`. [src:rfc-8446]

Like SSH public-key authentication, which proves key ownership without transmitting the private key, TLS `CertificateVerify` requires the server to sign the handshake transcript with its private key so an attacker cannot impersonate a server merely by replaying a public certificate. To filter traffic at Layer 3/4, a **stateless packet filter** evaluates each packet independently against configured rules (matching header fields such as IPs, ports, TCP flags, or IP protocol, as well as metadata such as ingress interface), whereas a **stateful firewall** tracks active connection tables and connection states so packets matching a tracked flow (whether initiated outbound, or inbound when policy permits, including a valid `SYN-ACK` during setup) pass while unsolicited packets matching no tracked flow are dropped. **VPNs** (IPsec ESP or WireGuard) encapsulate and encrypt entire inner IP packets between endpoints, hiding internal addresses and payloads across untrusted public networks. [src:peterson-davie-sec] [src:kurose-ross-ch8]

## Picture

```quarry-visual
caption: TLS 1.3 completes key exchange and server authentication in 1 RTT before encrypted HTTP flows. [src:rfc-8446]
alt: 'Sequence diagram between Client and Server showing TLS 1.3 1-RTT handshake: Client sends ClientHello + key_share; Server returns ServerHello + key_share + encrypted Cert + CertVerify + Finished; Client verifies CA chain and sends Finished + HTTPS GET; Server returns encrypted HTTPS 200 OK. [src:rfc-8446]'
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant C as Client
        participant S as Server
        C->>S: ClientHello + key_share
        S-->>C: ServerHello + key_share
        S-->>C: Enc[Cert + Verify + Fin]
        C->>S: Finished + HTTPS GET
        S-->>C: Enc[HTTPS 200 OK]
    title: TLS 1.3 1-RTT handshake
  alt: 'Sequence diagram between Client and Server showing TLS 1.3 1-RTT handshake: Client sends ClientHello + key_share; Server returns ServerHello + key_share + encrypted Cert + CertVerify + Finished; Client verifies CA chain and sends Finished + HTTPS GET; Server returns encrypted HTTPS 200 OK. [src:rfc-8446]'
```

![Sequence diagram between Client and Server showing TLS 1.3 1-RTT handshake: Client sends ClientHello + key_share; Server returns ServerHello + key_share + encrypted Cert + CertVerify + Finished; Client verifies CA chain and sends Finished + HTTPS GET; Server returns encrypted HTTPS 200 OK.](./assets/diagrams/tls-13-pki-firewalls-and-vpns-picture-1.svg)

## Why it works

TLS 1.3 runs a 1-RTT handshake compared with TLS 1.2's 2-RTT handshake and omits static RSA key transport in favor of ephemeral key exchange. [src:rfc-8446] Across production networks, TLS operates on transport streams, firewalls filter Layer 3 and Layer 4 headers and flow state, and VPNs encapsulate inner IP packets between gateways. [src:peterson-davie-sec]

## The rule

Authenticate server identity by validating the X.509 CA chain, hostname (`SAN`), and `CertificateVerify` signature; establish forward-secret AEAD session keys in 1 RTT via TLS 1.3 ephemeral ECDHE; filter flows with stateful firewalls; and tunnel untrusted links with VPNs. [src:rfc-8446] [src:peterson-davie-sec]

## How to do it

1. Verify a live TLS 1.3 handshake, certificate chain, and hostname from the terminal with `openssl s_client -connect example.org:443 -servername example.org -tls1_3 -verify_hostname example.org -verify_return_error`. [src:rfc-8446]
2. Check the X.509 validation fields covered by that command: valid signature chain up to a trusted Root CA, non-expired validity dates, and matching Subject Alternative Name (`SAN`), alongside the `CertificateVerify` handshake signature; certificate revocation checking (via CRL or OCSP) is not enabled by default in that command and depends on the client and its configuration. [src:rfc-8446]
3. Distinguish **forward secrecy** (ephemeral ECDHE keys destroyed after the session, so stealing the server's long-term private key later cannot decrypt past captures) from static key exchange. [src:rfc-8446]
4. Order firewall rules from most specific to default-deny at the bottom, and track active flows with **stateful** inspection when matching return packets to valid connection state. [src:peterson-davie-sec]

## Worked example

```quarry-example
- id: computer-networking/link-layer-security-and-diagnostics/tls-13-pki-firewalls-and-vpns/inspect-tls13-and-firewall-rules
  title: Inspect a preset TLS 1.3 handshake summary and evaluate stateful firewall rules
  code: |-
    python3 - <<'EOF'
    # 1) Inspect preset TLS 1.3 handshake fields and check literal SAN membership (not live cryptographic validation)
    requested_host = "example.org"
    handshake = {
        "protocol": "TLSv1.3",
        "cipher": "TLS_AES_256_GCM_SHA384",
        "sig_alg": "ECDSA",
        "chain_ok": True,
        "san": ["example.org", "www.example.org"],
    }
    host_ok = requested_host in handshake["san"]
    print(f"TLS check: {handshake['protocol']} {handshake['cipher']} sig={handshake['sig_alg']} chain_ok={handshake['chain_ok']} host_ok={host_ok}")

    # 2) Stateful firewall tracking active flows (src_ip, src_port, dst_ip, dst_port, proto)
    state_table = {("192.168.1.10", 51200, "93.184.215.14", 443, "TCP"): "ESTABLISHED"}
    def eval_inbound_ack(src, sport, dst, dport):
        rev_key = (dst, dport, src, sport, "TCP")
        return "ALLOW" if rev_key in state_table else "DROP"

    print("Inbound reply ACK:", eval_inbound_ack("93.184.215.14", 443, "192.168.1.10", 51200))
    print("Unsolicited probe ACK:", eval_inbound_ack("203.0.113.9", 4444, "192.168.1.10", 22))
    EOF
  stdin: ""
  output: |
    TLS check: TLSv1.3 TLS_AES_256_GCM_SHA384 sig=ECDSA chain_ok=True host_ok=True
    Inbound reply ACK: ALLOW
    Unsolicited probe ACK: DROP
  text: The script prints preset TLS 1.3 summary fields (`TLSv1.3`, `TLS_AES_256_GCM_SHA384`, `ECDSA`, and a preset `chain_ok` status) and checks literal membership of the requested hostname in the preset `SAN` list; it does not run a live handshake or perform CA-chain, `CertificateVerify`, or validity-date checks (which real TLS clients and `openssl s_client` perform during verification, while certificate revocation checking depends on the client and its configuration). In the stateful firewall model, the return `ACK` matching a tracked flow returns `ALLOW` while the unmatched `ACK` probe returns `DROP`. [src:rfc-8446] [src:peterson-davie-sec]
```

## Trace

```quarry-trace
caption: Compare how stateless firewalls, stateful firewalls, TLS, and VPNs filter or encrypt traffic [src:peterson-davie-sec]
columns:
- Defense
- Layer
- Mechanism
rows:
- cells:
  - Stateless packet filter
  - L3 / L4
  - Evaluates each packet independently against configured rules (IP, port, TCP flags, IP protocol, or ingress interface)
  text: Evaluates packets without tracking session state, so an ACK-only rule cannot tell whether an inbound TCP `ACK` matches a tracked connection. [src:peterson-davie-sec]
- cells:
  - Stateful firewall
  - L3 / L4
  - Tracks active session flows and connection state; permits packets matching tracked flows and policy
  text: Drops unsolicited inbound packets that match no tracked flow while permitting valid return packets for active sessions. [src:peterson-davie-sec]
- cells:
  - TLS 1.3 (HTTPS)
  - Above TCP
  - End-to-end confidentiality, authenticated integrity (AEAD), and CA-verified server identity
  text: Encrypts application payload across untrusted routers and Wi-Fi links; IP headers and plaintext SNI remain visible. [src:rfc-8446]
- cells:
  - VPN (IPsec / WireGuard)
  - L3 tunnel
  - Encrypts entire inner IP packets (including destination IPs and ports) between gateways
  text: Tunnels encrypted inner IP traffic for remote hosts or branch gateways across untrusted public networks. [src:peterson-davie-sec]
```

## The trap

Do not assume HTTPS hides which website IP or domain you connected to: IP headers stay unencrypted so routers can forward packets, and DNS queries or plaintext TLS SNI reveal the hostname unless Encrypted Client Hello (ECH) and DNS-over-HTTPS (DoH) are also enabled. Also remember a valid TLS certificate proves **identity** of the domain name you requested (`phishing-bank.example`), NOT that the site owner is trustworthy. [src:rfc-8446]

## Quick checks

```quarry-quick
- id: computer-networking/link-layer-security-and-diagnostics/tls-13-pki-firewalls-and-vpns/forward-secrecy-benefit
  q: What security property does ephemeral ECDHE key exchange give TLS 1.3 (forward secrecy)?
  a: Even if an attacker records encrypted traffic today and steals the server's long-term private certificate key years later, they cannot decrypt the recorded sessions.
  why: Session keys are derived from temporary Diffie-Hellman parameters erased after the handshake, not from encrypting a secret under the server's static certificate key.
  cite: rfc-8446
- id: computer-networking/link-layer-security-and-diagnostics/tls-13-pki-firewalls-and-vpns/certificate-verify-role
  q: Why isn't sending a valid X.509 certificate alone enough to prove a server's identity during TLS?
  a: Certificates are public and anyone can copy one; the server must also sign the handshake transcript (`CertificateVerify`) using the matching private key.
  why: Only the true holder of the private key corresponding to the certified public key can produce a valid signature over the fresh handshake nonces.
  cite: rfc-8446
- id: computer-networking/link-layer-security-and-diagnostics/tls-13-pki-firewalls-and-vpns/stateful-vs-stateless-firewall
  q: How does a stateful firewall handle unsolicited inbound TCP packets with the `ACK` flag set differently from an ACK-allowing stateless packet filter?
  a: A stateful firewall checks whether the packet matches a tracked flow and valid connection state and drops unsolicited `ACK` packets, whereas an ACK-only stateless rule can admit crafted packets that match its filters.
  why: Tracking connection state lets the firewall permit packets belonging to valid tracked flows (including policy-permitted inbound flows or a valid `SYN-ACK` during setup) while dropping forged stray `ACK` packets.
  cite: peterson-davie-sec
```
