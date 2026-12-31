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
    title: 'Computer Networks: A Systems Approach: 8.5 Example Systems'
    url: https://book.systemsapproach.org/security/systems.html
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "8.5.4 IP Security (IPsec); 8.5.6 Firewalls"
  - id: peterson-davie-crypto
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 8.2 Cryptographic Building Blocks'
    url: https://book.systemsapproach.org/security/crypto.html
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "8.2.3 Public-Key Ciphers"
  - id: peterson-davie-ip
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 3.3 Internet (IP)'
    url: https://book.systemsapproach.org/internetworking/basic-ip.html
    accessed: "2026-12-23"
    license: CC BY 4.0
    section: "3.3.4 Datagram Forwarding in IP"
  - id: nist-sp-800-41
    publisher: National Institute of Standards and Technology
    title: 'NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy'
    url: https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-41r1.pdf
    accessed: "2026-12-24"
    license: Not subject to copyright
    section: "2.1 Firewall Technologies"
  - id: mdn-page-load
    publisher: Mozilla
    title: 'MDN Web Docs: Populating the page: how browsers work'
    url: https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/How_browsers_work
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
    section: TLS negotiation
  - id: dordal-tls
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 29 Public-Key Encryption'
    url: https://intronetworks.cs.luc.edu/current2/html/publickey.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
    section: "29.5.2 TLS"
  - id: openssl-s-client
    publisher: OpenSSL Project
    title: 'OpenSSL Documentation: openssl-s_client'
    url: https://docs.openssl.org/master/man1/openssl-s_client/
    accessed: "2026-12-24"
    license: Apache License 2.0
  - id: openssl-verification
    publisher: OpenSSL Project
    title: 'OpenSSL Documentation: openssl-verification-options'
    url: https://docs.openssl.org/master/man1/openssl-verification-options/
    accessed: "2026-12-24"
    license: Apache License 2.0
  - id: openssl-verify-param
    publisher: OpenSSL Project
    title: 'OpenSSL Documentation: X509_VERIFY_PARAM_set_flags'
    url: https://docs.openssl.org/master/man3/X509_VERIFY_PARAM_set_flags/#verification-flags
    accessed: "2026-12-24"
    license: Apache License 2.0
    section: Verification flags
  - id: rfc-4252
    publisher: IETF
    title: 'RFC 4252: The Secure Shell (SSH) Authentication Protocol'
    url: https://www.rfc-editor.org/rfc/rfc4252.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "7. Public Key Authentication Method: \"publickey\""
  - id: wireguard-paper
    publisher: Jason A. Donenfeld
    title: 'WireGuard: Next Generation Kernel Network Tunnel'
    url: https://www.wireguard.com/papers/wireguard.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "3 Send/Receive Flow"
  - id: rfc-9849
    publisher: IETF
    title: 'RFC 9849: TLS Encrypted Client Hello'
    url: https://www.rfc-editor.org/rfc/rfc9849.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "1. Introduction"
  - id: ic3-https-phishing
    publisher: FBI Internet Crime Complaint Center
    title: Cyber Actors Exploit 'Secure' Websites In Phishing Campaigns
    url: https://www.ic3.gov/PSA/2019/PSA190610
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cisco-access-lists
    publisher: Cisco
    title: Configure IP Access Lists
    url: https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html
    accessed: "2026-12-24"
    license: All rights reserved
    section: Process ACLs
  - id: iptables-extensions-man
    publisher: Netfilter project (man7.org)
    title: 'iptables-extensions(8): list of extensions in the standard iptables distribution'
    url: https://man7.org/linux/man-pages/man8/iptables-extensions.8.html
    accessed: "2026-12-24"
    license: All rights reserved
---

# TLS 1.3, PKI, firewalls, and VPNs

## In plain words

**TLS 1.3 (RFC 8446)** secures internet traffic such as **HTTPS** normally in a single round trip, by combining ephemeral **ECDHE** key exchange (providing forward secrecy), **X.509 PKI certificates** (proving server identity via trusted Certificate Authorities), and **AEAD** symmetric encryption (providing confidentiality and authenticated integrity that detects modification). [src:rfc-8446] [src:mdn-page-load] At network edges, **stateless and stateful firewalls** filter packets while **VPNs** wrap entire IP packets inside encrypted tunnels. [src:peterson-davie-sec]

Because public-key encryption is computationally slower than symmetric ciphers, TLS uses public-key cryptography during the handshake to authenticate the server and derive fresh symmetric session keys, then encrypts all bulk data with fast AEAD ciphers (AES-GCM or ChaCha20-Poly1305). [src:peterson-davie-crypto] [src:rfc-8446] In **TLS 1.3**, the client sends `ClientHello` **along with its ephemeral `key_share`** on flight 1; the server replies in one RTT with `ServerHello`, its own `key_share`, and (already encrypted) its `EncryptedExtensions`, its **X.509 certificate chain**, a **`CertificateVerify`** digital signature made with its private key, and `Finished`. If the server cannot use the offered key share but supports another group that the client listed, it asks for that one with `HelloRetryRequest`, which costs one more round trip. [src:rfc-8446] The browser walks the certificate chain up to a pre-installed **Root CA**, checks the hostname (`SAN`) and validity dates, and verifies the signature before sending `Finished` plus the encrypted `HTTP GET`. [src:dordal-tls] [src:openssl-verification] [src:rfc-8446]

Like SSH public-key authentication, which proves key ownership without transmitting the private key, TLS `CertificateVerify` requires the server to sign the handshake transcript with its private key so an attacker cannot impersonate a server merely by replaying a public certificate. [src:rfc-4252] [src:rfc-8446] To filter traffic at Layer 3/4, a **stateless packet filter** evaluates each packet independently against configured rules (matching header fields such as IPs, ports, TCP flags, or IP protocol, as well as metadata such as ingress interface), whereas a **stateful firewall** tracks active connection tables and connection states so packets matching a tracked flow (whether initiated outbound, or inbound when policy permits, including a valid `SYN-ACK` during setup) pass, and a default-deny inbound rule drops unsolicited packets that match no tracked flow. [src:nist-sp-800-41] [src:peterson-davie-sec] [src:iptables-extensions-man] **VPNs** (such as WireGuard, or IPsec ESP in tunnel mode with encryption) encapsulate and encrypt entire inner IP packets between endpoints, hiding internal addresses and payloads across untrusted public networks. [src:peterson-davie-sec] [src:wireguard-paper]

## Picture

```quarry-visual
caption: TLS 1.3 completes key exchange and server authentication in 1 RTT, when the server accepts the client's first key share, before encrypted HTTP flows. [src:rfc-8446]
alt: 'Sequence diagram between Client and Server showing TLS 1.3 1-RTT handshake: Client sends ClientHello + key_share; Server returns ServerHello + key_share + encrypted EncryptedExtensions + Cert + CertVerify + Finished; Client verifies CA chain and sends Finished + HTTPS GET; Server returns encrypted HTTPS 200 OK. [src:rfc-8446]'
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant C as Client
        participant S as Server
        C->>S: ClientHello + key_share
        S-->>C: ServerHello + key_share
        S-->>C: Enc[Ext + Cert + Verify + Fin]
        C->>S: Finished + HTTPS GET
        S-->>C: Enc[HTTPS 200 OK]
    title: TLS 1.3 1-RTT handshake
  alt: 'Sequence diagram between Client and Server showing TLS 1.3 1-RTT handshake: Client sends ClientHello + key_share; Server returns ServerHello + key_share + encrypted EncryptedExtensions + Cert + CertVerify + Finished; Client verifies CA chain and sends Finished + HTTPS GET; Server returns encrypted HTTPS 200 OK. [src:rfc-8446]'
```

![Sequence diagram between Client and Server showing TLS 1.3 1-RTT handshake: Client sends ClientHello + key_share; Server returns ServerHello + key_share + encrypted EncryptedExtensions + Cert + CertVerify + Finished; Client verifies CA chain and sends Finished + HTTPS GET; Server returns encrypted HTTPS 200 OK.](./assets/diagrams/tls-13-pki-firewalls-and-vpns-picture-1.svg)

## Why it works

TLS 1.3 normally completes a new handshake in 1 RTT, compared with 2 RTTs for TLS 1.2, and omits static RSA key transport in favor of ephemeral key exchange. [src:rfc-8446] [src:mdn-page-load] Across production networks, TLS operates on transport streams, firewalls filter Layer 3 and Layer 4 headers and flow state, and VPNs encapsulate inner IP packets between gateways. [src:peterson-davie-sec]

## The rule

Authenticate server identity by validating the X.509 CA chain, hostname (`SAN`), and `CertificateVerify` signature; establish forward-secret AEAD session keys via TLS 1.3 ephemeral ECDHE; filter flows with stateful firewalls; and tunnel untrusted links with VPNs. [src:openssl-verification] [src:rfc-8446] [src:peterson-davie-sec]

## How to do it

1. Verify a live TLS 1.3 handshake, certificate chain, and hostname from the terminal with `openssl s_client -connect example.org:443 -servername example.org -tls1_3 -verify_hostname example.org -verify_return_error`. [src:openssl-s-client] [src:openssl-verification]
2. Check what the client verifies there: the signatures in a certificate chain that ends in a trust anchor (commonly a root CA, whose own signature is not checked), the validity dates against the current time, the hostname against the names in the server certificate's Subject Alternative Name (`SAN`), and the server's `CertificateVerify` signature over the handshake. [src:openssl-s-client] [src:openssl-verification] [src:rfc-8446] OpenSSL leaves the revocation checks of the server's own certificate (CRL and OCSP) off by default; `-crl_check`, for example, turns the CRL check on, which fails when no valid CRL can be found. [src:openssl-verify-param] [src:openssl-verification]
3. Distinguish **forward secrecy** (ephemeral ECDHE private keys thrown away after the handshake, so stealing the server's long-term private key later cannot decrypt past captures) from static key exchange. [src:rfc-8446]
4. Order firewall rules from most specific to default-deny at the bottom, and track active flows with **stateful** inspection when matching return packets to valid connection state. [src:cisco-access-lists] [src:nist-sp-800-41]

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
  text: The script prints preset TLS 1.3 summary fields (`TLSv1.3`, `TLS_AES_256_GCM_SHA384`, `ECDSA`, and a preset `chain_ok` status) and checks literal membership of the requested hostname in the preset `SAN` list; it does not run a live handshake or perform CA-chain, `CertificateVerify`, or validity-date checks (which real TLS clients and `openssl s_client` perform during verification, while certificate revocation checking depends on the client and its configuration). [src:openssl-verification] [src:openssl-s-client] [src:rfc-8446] In the stateful firewall model, the return `ACK` matching a tracked flow returns `ALLOW` while the unmatched `ACK` probe returns `DROP`. [src:nist-sp-800-41]
```

## Trace

```quarry-trace
caption: Compare how stateless firewalls, stateful firewalls, TLS, and VPNs filter or encrypt traffic
columns:
- Defense
- Layer
- Mechanism
rows:
- cells:
  - Stateless packet filter
  - L3 / L4
  - Evaluates each packet independently against configured rules (IP, port, TCP flags, IP protocol, or ingress interface)
  text: Evaluates packets without tracking session state, so an ACK-only rule cannot tell whether an inbound TCP `ACK` matches a tracked connection. [src:peterson-davie-sec] [src:nist-sp-800-41]
- cells:
  - Stateful firewall
  - L3 / L4
  - Tracks active session flows and connection state; permits packets matching tracked flows and policy
  text: With a default-deny inbound rule, drops unsolicited packets that match no tracked flow while permitting valid return packets for active sessions. [src:nist-sp-800-41] [src:peterson-davie-sec]
- cells:
  - TLS 1.3 (HTTPS)
  - Above TCP (inside QUIC over UDP for HTTP/3)
  - Confidentiality and authenticated integrity (AEAD) between client and server, with the server's identity normally proved by a CA-issued certificate
  text: Encrypts application payload across untrusted routers and Wi-Fi links; IP headers remain visible, and so does the hostname in the SNI unless Encrypted Client Hello hides it. [src:rfc-8446] [src:rfc-9849]
- cells:
  - VPN (IPsec tunnel mode with encryption / WireGuard)
  - L3 tunnel
  - Encrypts entire inner IP packets (including destination IPs and ports) between the tunnel endpoints
  text: An observer on the public internet can see the two tunnel endpoints and how much they send, while the inner packets stay encrypted. Branch offices join their networks this way. [src:nist-sp-800-41] [src:peterson-davie-sec]
```

## The trap

Do not assume HTTPS hides which website IP or domain you connected to: IP headers stay unencrypted so routers can forward packets, and plaintext DNS queries or TLS SNI reveal the hostname unless both encrypted DNS (such as DNS over HTTPS or DNS over TLS) and Encrypted Client Hello (ECH) are in use. [src:rfc-9849] [src:peterson-davie-ip] Also remember a valid TLS certificate proves **identity** of the domain name you requested (`phishing-bank.example`), NOT that the site owner is trustworthy. [src:dordal-tls] [src:ic3-https-phishing]

## Quick checks

```quarry-quick
- id: computer-networking/link-layer-security-and-diagnostics/tls-13-pki-firewalls-and-vpns/forward-secrecy-benefit
  q: What security property does ephemeral ECDHE key exchange give TLS 1.3 (forward secrecy)?
  a: Even if an attacker records encrypted traffic today and steals the server's long-term private certificate key years later, that key does not decrypt the recorded sessions.
  why: Session keys are derived from temporary Diffie-Hellman parameters erased after the handshake, not from encrypting a secret under the server's static certificate key.
  cite: rfc-8446
- id: computer-networking/link-layer-security-and-diagnostics/tls-13-pki-firewalls-and-vpns/certificate-verify-role
  q: Why isn't sending a valid X.509 certificate alone enough to prove a server's identity during TLS?
  a: Certificates are public and anyone can copy one; the server must also sign the handshake transcript (`CertificateVerify`) using the matching private key.
  why: Only the true holder of the private key corresponding to the certified public key can produce a valid signature over the fresh handshake nonces.
  cite: rfc-8446
- id: computer-networking/link-layer-security-and-diagnostics/tls-13-pki-firewalls-and-vpns/stateful-vs-stateless-firewall
  q: How does a stateful firewall with a default-deny inbound rule handle unsolicited inbound TCP packets with the `ACK` flag set differently from an ACK-allowing stateless packet filter?
  a: A stateful firewall checks whether the packet matches a tracked flow and valid connection state and drops unsolicited `ACK` packets, whereas an ACK-only stateless rule can admit crafted packets that match its filters.
  why: Any sender can set the `ACK` flag, so the flag does not show that a packet belongs to a connection the firewall already tracks.
  cite: peterson-davie-sec
```
