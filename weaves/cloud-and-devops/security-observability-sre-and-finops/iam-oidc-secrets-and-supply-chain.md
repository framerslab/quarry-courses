---
id: "49f4672c-c18c-5c64-b574-b8c07f2a98c7"
slug: iam-oidc-secrets-and-supply-chain
title: IAM, secrets and supply chain
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/security-observability-sre-and-finops/iam-oidc-secrets-and-supply-chain
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: aws-iam
    publisher: Amazon Web Services
    title: 'AWS IAM Best Practices: Least Privilege, MFA, and Temporary Credentials'
    url: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
    accessed: "2026-12-09"
  - id: slsa-spec
    publisher: OpenSSF / SLSA
    title: 'SLSA Specification v1.0: Supply Chain Levels for Software Artifacts'
    url: https://slsa.dev/spec/v1.0/about
    accessed: "2026-12-09"
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: Security Pillar'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html
    accessed: "2026-12-09"
---

# IAM, secrets and supply chain

## In plain words

Cloud security replaces static long-lived API keys with least-privilege IAM policies, short-lived OIDC workload identities, centralized secrets managers with rotation, and signed container digests paired with Software Bills of Materials (SBOMs) so deployment admission policies can verify artifact provenance before execution. [src:aws-iam] [src:slsa-spec]

Both cloud IAM and Kubernetes RBAC follow default-deny least privilege, granting each workload only the narrow actions and resource scopes it needs. Enforcing multi-factor authentication for human administrators and short-lived OIDC tokens for CI workloads requires a second factor for human sign-ins and replaces static CI keys with short-lived federated sessions. Rather than saving permanent cloud keys in CI settings, a runner requests a signed OIDC JWT scoped to one repository and branch, exchanges it with cloud STS for 15-minute temporary credentials, and pulls runtime database passwords from a dedicated secrets manager. [src:aws-iam]

Never bake API keys into Dockerfile layers; generate an SBOM and sign promoted container digests so deployment admission policies can verify provenance before running. Generating a CycloneDX or SPDX SBOM in CI creates a queryable inventory of packages and versions across deployed digests, and cryptographic image signatures (such as Sigstore Cosign) allow a cluster admission policy to reject unsigned or tampered images when enforcement is enabled. [src:slsa-spec] [src:aws-well-architected]

## Picture

```quarry-visual
caption: OIDC workload federation replaces permanent cloud keys with short-lived, branch-scoped credentials. [src:aws-iam]
alt: 'Sequence diagram across CI Runner, OIDC Issuer, Cloud STS, and Secrets Mgr: CI Runner requests a scoped JWT, receives a signed JWT, exchanges it at Cloud STS for 15-minute temporary credentials, and reads a rotated secret from Secrets Mgr. [src:aws-iam]'
text: In this federation flow, the CI job exchanges a repository- and branch-scoped OIDC JWT for short-lived STS credentials instead of authenticating with a static access key. [src:aws-iam]
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant C as CI Runner
        participant O as OIDC Issuer
        participant S as Cloud STS
        participant M as Secrets Mgr
        C->>O: Request scoped JWT
        O-->>C: Signed JWT (repo+main)
        C->>S: AssumeRoleWithWebId
        S-->>C: Temp creds (15m TTL)
        C->>M: Read rotated secret
    title: Keyless OIDC workload federation
  alt: Sequence diagram showing CI Runner requesting scoped JWT from OIDC Issuer, receiving signed JWT, exchanging it at Cloud STS for 15-minute temporary credentials, and reading a rotated secret from Secrets Mgr. [src:aws-iam]
```

![Sequence diagram showing CI Runner requesting scoped JWT from OIDC Issuer, receiving signed JWT, exchanging it at Cloud STS for 15-minute temporary credentials, and reading a rotated secret from Secrets Mgr.](./assets/diagrams/iam-oidc-secrets-and-supply-chain-picture-1.svg)

## Why it works

Static long-lived cloud keys leaked in Git history, logs, or compromised CI runners are one of the fastest paths to full account takeover. Similarly, an unverified container registry lets an attacker who compromises a single build dependency push malicious binaries into production unless provenance and signatures are checked. [src:aws-iam] [src:slsa-spec]

## The rule

Replace static cloud credentials with OIDC workload identity and short-lived roles, scope IAM policies to the required actions and to specific resource ARNs wherever those actions support resource-level permissions, store secrets in an audited secrets manager, and sign images with SBOM attestations. [src:aws-iam] [src:slsa-spec]

## How to do it

1. Scope IAM policies to required actions (such as s3:GetObject) and specific resource ARNs wherever those actions support resource-level permissions (avoiding Action: * on Resource: *), and require MFA for all human logins. [src:aws-iam]
2. Configure OIDC trust policies tying CI deployments to the exact repository and either a branch (such as refs/heads/main) or a protected environment claim, requesting 15-minute STS session lifetimes. [src:aws-iam]
3. Move database passwords and third-party tokens into a managed secrets store with automatic rotation and pre-commit secret scanning on Git repositories. [src:aws-well-architected]
4. Emit an SBOM and sign the container image digest in CI, then enforce signature verification before deploying to production clusters. [src:slsa-spec]

## Worked example

```quarry-example
- id: cloud-and-devops/security-observability-sre-and-finops/iam-oidc-secrets-and-supply-chain/oidc-trust-and-iam
  title: Separate OIDC role trust policy and least-privilege IAM permissions policy
  code: |-
    // 1. Role Trust Policy (set role MaxSessionDuration >= 3600s; IAM minimum is 3600s)
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "AllowMainBranchOIDCDeploy",
          "Effect": "Allow",
          "Action": "sts:AssumeRoleWithWebIdentity",
          "Principal": { "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com" },
          "Condition": {
            "StringEquals": {
              "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
              "token.actions.githubusercontent.com:sub": "repo:acme/orders:ref:refs/heads/main"
            }
          }
        }
      ]
    }

    // 2. Identity Permissions Policy (attached to the same role)
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "ReadOrdersSecretPrefix",
          "Effect": "Allow",
          "Action": ["secretsmanager:GetSecretValue"],
          "Resource": "arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/orders-db-*"
        }
      ]
    }
    // Token exchange requests --duration-seconds 900 (15 minutes) from STS
  stdin: ""
  output: |-
    Hand-written policy evaluation against these two separate AWS documents (JSON alone emits no output): [src:aws-iam]
    - Set role MaxSessionDuration to at least 3,600 seconds (the IAM minimum) and pass --duration-seconds 900 to STS for a 15-minute session
    - Fork PR (sub=repo:acme/orders:pull_request) -> trust policy sub condition does not match -> STS denies AssumeRoleWithWebIdentity
    - Main branch push with --duration-seconds 900 -> trust policy matches sub and aud -> STS issues 15-minute temporary credentials
    - With those credentials, reading a secret matching prod/orders-db-* is allowed (note wildcard suffix can match multiple secrets with that prefix), while prod/billing-db-* does not match and is denied
  text: 'AWS separates the role trust policy from the identity permissions policy: here the trust policy allows matching main-branch tokens with the expected audience, and the permissions policy allows reads of secrets matching prod/orders-db-*. Set the role''s MaxSessionDuration to at least 3,600 seconds (IAM''s minimum) and request 900 seconds from STS for a 15-minute session. [src:aws-iam]'
```

## Trace

```quarry-trace
caption: Trace four common DevSecOps pitfalls and their hardened replacements. [src:aws-iam] [src:slsa-spec]
columns:
- Insecure shortcut
- Exposure risk
- Hardened control
rows:
- cells:
  - Static AWS keys in CI
  - Leaked long-term AWS access keys can be used while they remain active
  - OIDC federation with 15m TTL
  text: Leaked long-term AWS access keys can be used while they remain active, whereas short-lived STS tokens expire automatically. [src:aws-iam]
- cells:
  - 'Wildcard Resource: *'
  - Broad access across unrelated resources
  - Specific ARN where supported
  text: Scoping policies to specific resource ARNs where supported limits which resources a workload role is authorized to access. [src:aws-iam]
- cells:
  - Secrets in Dockerfile ENV
  - Visible via docker inspect
  - Runtime fetch from secrets manager
  text: Fetching secrets at runtime avoids baking those credentials into Dockerfile ENV metadata or image layers. [src:aws-well-architected]
- cells:
  - Unsigned mutable tags
  - Registry hijack runs bad code
  - Signed @sha256 digest + SBOM
  text: Admission policy checks signature before starting Pods. [src:slsa-spec]
```

## The trap

Writing an OIDC trust condition with a loose wildcard like repo:acme/*:* allows any branch (or even an unreviewed pull request) in any repository of the organization to assume your production deploy role. Always pin the exact repository AND branch or protected environment in the OIDC sub claim. [src:aws-iam]

## Quick checks

```quarry-quick
- id: cloud-and-devops/security-observability-sre-and-finops/iam-oidc-secrets-and-supply-chain/qc-oidc-benefit
  q: How does OIDC workload federation differ from storing an IAM access key and secret key inside CI environment variables?
  a: AWS STS exchanges a CI-issued OIDC token for temporary credentials after checking the role's trust conditions (such as repository and branch), removing the need to store a long-lived AWS key in CI.
  why: Temporary credentials expire automatically after their configured session duration instead of persisting as static keys in CI configuration.
  cite: aws-iam
- id: cloud-and-devops/security-observability-sre-and-finops/iam-oidc-secrets-and-supply-chain/qc-sbom-role
  q: A zero-day vulnerability is announced in an open-source compression library. What does an SBOM inventory record that teams query to find affected deployments?
  a: Teams query stored SBOMs for the affected library versions and match the resulting image digests to the deployment inventory without inspecting running hosts.
  why: Complete, current SBOMs record the transitive packages and versions included in each release artifact.
  cite: slsa-spec
- id: cloud-and-devops/security-observability-sre-and-finops/iam-oidc-secrets-and-supply-chain/qc-env-secrets
  q: Why should a production database password not be passed in Dockerfile ENV DB_PASS=... even in a private registry?
  a: Docker stores Dockerfile ENV values in the image configuration, so anyone who can pull the image can inspect that configuration and recover the plaintext password.
  why: Secrets should be injected at runtime from an audited secrets manager rather than baked into images.
  cite: aws-well-architected
```
