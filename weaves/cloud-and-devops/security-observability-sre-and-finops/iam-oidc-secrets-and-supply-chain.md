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
    title: 'SLSA Specification v1.0: Supply chain threats'
    url: https://slsa.dev/spec/v1.0/threats-overview
    accessed: "2026-12-24"
    license: Community Specification License 1.0
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: SEC02-BP03 Store and use secrets securely'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/sec02-bp03.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-temporary-credentials
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: SEC02-BP02 Use temporary credentials'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/sec02-bp02.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: github-oidc-aws
    publisher: GitHub
    title: 'GitHub Docs: Configuring OpenID Connect in Amazon Web Services'
    url: https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws
    accessed: "2026-12-24"
    license: All rights reserved
  - id: github-secure-use
    publisher: GitHub
    title: 'GitHub Docs: Secure use reference'
    url: https://docs.github.com/en/actions/reference/security/secure-use
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-oidc-role
    publisher: Amazon Web Services
    title: 'AWS Identity and Access Management User Guide: Create a role for OpenID Connect federation (console)'
    url: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html#idp_oidc_Create_GitHub
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-sts-web-identity
    publisher: Amazon Web Services
    title: 'AWS Security Token Service API Reference: AssumeRoleWithWebIdentity'
    url: https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-iam-controls
    publisher: Amazon Web Services
    title: 'AWS Security Hub User Guide: Security Hub CSPM controls for IAM'
    url: https://docs.aws.amazon.com/securityhub/latest/userguide/iam-controls.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-resource-level-permissions
    publisher: Amazon Web Services
    title: 'AWS Service Authorization Reference: Actions, resources, and condition keys for AWS services'
    url: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html#actions_table
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: Actions table
  - id: k8s-authorization
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'Kubernetes Documentation: Authorization'
    url: https://kubernetes.io/docs/reference/access-authn-authz/authorization/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-rbac-good-practices
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'Kubernetes Documentation: Role Based Access Control Good Practices'
    url: https://kubernetes.io/docs/concepts/security/rbac-good-practices/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: docker-secrets-in-env
    publisher: Docker
    title: 'Docker Docs: Build checks, SecretsUsedInArgOrEnv'
    url: https://docs.docker.com/reference/build-checks/secrets-used-in-arg-or-env/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: eks-image-security
    publisher: Amazon Web Services
    title: 'Amazon EKS Best Practices Guide: Image security'
    url: https://docs.aws.amazon.com/eks/latest/best-practices/image-security.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: sigstore-verify
    publisher: Sigstore
    title: 'Sigstore documentation: Verifying Signatures'
    url: https://docs.sigstore.dev/cosign/verifying/verify/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-inspector-sbom
    publisher: Amazon Web Services
    title: 'Amazon Inspector User Guide: Exporting SBOMs with Amazon Inspector'
    url: https://docs.aws.amazon.com/inspector/latest/user/sbom-export.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
---

# IAM, secrets and supply chain

## In plain words

Cloud security replaces static long-lived API keys with least-privilege IAM policies, short-lived OIDC workload identities, [src:aws-iam] [src:github-oidc-aws] centralized secrets managers with rotation, [src:aws-well-architected] and signed container digests paired with Software Bills of Materials (SBOMs) so an admission policy can check an image's signature before it runs. [src:eks-image-security] [src:sigstore-verify]

Both cloud IAM and Kubernetes RBAC deny by default, so a workload can do only what its policies and roles grant. Least privilege is your part: keep each grant to the narrow actions and resource scopes the workload needs. [src:aws-iam-controls] [src:k8s-authorization] [src:k8s-rbac-good-practices] Enforcing multi-factor authentication for human administrators and short-lived OIDC tokens for CI workloads requires a second factor for human sign-ins and replaces static CI keys with short-lived federated sessions. [src:aws-iam] [src:github-oidc-aws] Rather than saving permanent cloud keys in CI settings, a runner requests a signed OIDC JWT scoped to one repository and branch, exchanges it with cloud STS for 15-minute temporary credentials, [src:github-oidc-aws] [src:aws-oidc-role] [src:aws-sts-web-identity] and pulls runtime database passwords from a dedicated secrets manager. [src:aws-well-architected]

Never bake API keys into Dockerfile layers; generate an SBOM and sign promoted container digests so an admission policy can check the signature before running. [src:docker-secrets-in-env] [src:eks-image-security] [src:sigstore-verify] A CycloneDX or SPDX SBOM generated in CI lists an image's packages and versions. Stored under each image digest and matched with the digests that run, SBOMs show which deployments hold a given package, [src:aws-inspector-sbom] [src:eks-image-security] and cryptographic image signatures (such as Sigstore Cosign) allow a cluster admission policy to reject unsigned or tampered images when enforcement is enabled. [src:eks-image-security] [src:sigstore-verify]

## Picture

```quarry-visual
caption: OIDC workload federation replaces permanent cloud keys with short-lived, branch-scoped credentials. [src:github-oidc-aws] [src:aws-oidc-role]
alt: 'Sequence diagram across CI Runner, OIDC Issuer, Cloud STS, and Secrets Mgr: CI Runner requests a scoped JWT, receives a signed JWT, exchanges it at Cloud STS for 15-minute temporary credentials, and reads a rotated secret from Secrets Mgr.'
text: In this federation flow, the CI job exchanges a repository- and branch-scoped OIDC JWT for short-lived STS credentials instead of authenticating with a static access key. [src:github-oidc-aws] [src:aws-oidc-role]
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
        C->>S: AssumeRoleWithWebIdentity
        S-->>C: Temp creds (15m TTL)
        C->>M: Read rotated secret
    title: Keyless OIDC workload federation
  alt: Sequence diagram showing CI Runner requesting scoped JWT from OIDC Issuer, receiving signed JWT, exchanging it at Cloud STS for 15-minute temporary credentials, and reading a rotated secret from Secrets Mgr.
```

![Sequence diagram showing CI Runner requesting scoped JWT from OIDC Issuer, receiving signed JWT, exchanging it at Cloud STS for 15-minute temporary credentials, and reading a rotated secret from Secrets Mgr.](./assets/diagrams/iam-oidc-secrets-and-supply-chain-picture-1.svg)

## Why it works

Static long-lived cloud keys leaked in Git history, logs, or compromised CI runners stay usable until someone finds and revokes them, so whoever picks one up can keep acting as that identity in the account. [src:aws-temporary-credentials] [src:github-secure-use] Similarly, without a signature check, an attacker who can write to the container registry can move a tag and put a malicious image into every deployment that follows the tag. A signature checked against an approved key or signer identity shows who signed this exact digest. How the image was built takes a signed provenance record, and a compromised dependency inside a properly built image takes its own defense, such as scanning. [src:slsa-spec] [src:eks-image-security]

## The rule

Replace static cloud credentials with OIDC workload identity and short-lived roles, [src:aws-iam] scope IAM policies to the required actions and to specific resource ARNs wherever those actions support resource-level permissions, [src:aws-iam] [src:aws-resource-level-permissions] store secrets in an audited secrets manager, [src:aws-well-architected] and sign images and keep an SBOM for each. [src:eks-image-security]

## How to do it

1. Scope IAM policies to required actions (such as s3:GetObject) and specific resource ARNs wherever those actions support resource-level permissions [src:aws-iam] [src:aws-resource-level-permissions] (avoiding Action: * on Resource: *), and require MFA for all human logins. [src:aws-iam-controls] [src:aws-iam]
2. Configure OIDC trust policies tying CI deployments to the exact repository and either a branch (such as refs/heads/main) or a protected environment claim, requesting 15-minute STS session lifetimes. [src:github-oidc-aws] [src:aws-oidc-role] [src:aws-sts-web-identity]
3. Move database passwords and third-party tokens into a managed secrets store with automatic rotation and pre-commit secret scanning on Git repositories. [src:aws-well-architected]
4. Emit an SBOM and sign the container image digest in CI, then have the cluster verify each signature against an approved key, or an approved signer identity and issuer, before it runs the image. [src:eks-image-security] [src:sigstore-verify]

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
    Hand-written policy evaluation against these two separate AWS documents (JSON alone emits no output):
    - Set role MaxSessionDuration to at least 3,600 seconds (the IAM minimum) and pass --duration-seconds 900 to STS for a 15-minute session
    - Pull request run (sub=repo:acme/orders:pull_request) -> trust policy sub condition does not match -> STS denies AssumeRoleWithWebIdentity
    - Main branch push with --duration-seconds 900 -> trust policy matches sub and aud -> STS issues 15-minute temporary credentials
    - With those credentials, reading a secret matching prod/orders-db-* is allowed (note wildcard suffix can match multiple secrets with that prefix), while prod/billing-db-* does not match and is denied
  text: 'AWS separates the role trust policy from the identity permissions policy: [src:aws-oidc-role] here the trust policy allows matching main-branch tokens with the expected audience, and the permissions policy allows reads of secrets matching prod/orders-db-*. GitHub repositories created after July 15, 2026 also carry owner and repository IDs in the sub claim, such as repo:acme@123456/orders@456789:ref:refs/heads/main, so write the condition in the format your repository uses. [src:github-oidc-aws] Set the role''s MaxSessionDuration to at least 3,600 seconds (IAM''s minimum) and request 900 seconds from STS for a 15-minute session. [src:aws-sts-web-identity]'
```

## Trace

```quarry-trace
caption: Trace four common DevSecOps pitfalls and their hardened replacements.
columns:
- Insecure shortcut
- Exposure risk
- Hardened control
rows:
- cells:
  - Static AWS keys in CI
  - Leaked long-term AWS access keys can be used while they remain active
  - OIDC federation with 15m TTL
  text: The role's trust policy can also name one repository and branch, so a token from another repository is refused. [src:github-oidc-aws] [src:aws-temporary-credentials]
- cells:
  - 'Wildcard Resource: *'
  - Broad access across unrelated resources
  - Specific ARN where supported
  text: A narrow grant limits what a stolen role can reach through it. [src:aws-iam] [src:aws-resource-level-permissions]
- cells:
  - Secrets in Dockerfile ENV
  - Visible via docker inspect
  - Runtime fetch from secrets manager
  text: With a runtime fetch, the app gets a rotated password at its next fetch or restart, without a new image. [src:aws-well-architected] [src:docker-secrets-in-env]
- cells:
  - Unsigned mutable tags
  - A hijacked registry can serve bad code
  - Signed @sha256 digest + SBOM
  text: 'The signature check can stop a changed image. The SBOM blocks nothing by itself: it shows which images hold a package once a flaw in it is known. [src:eks-image-security] [src:sigstore-verify]'
```

## The trap

Writing an OIDC trust condition that uses StringLike with a loose wildcard such as repo:acme/*:* lets a workflow run on any branch of every repository whose sub claim has that form assume your production deploy role. [src:github-oidc-aws] [src:aws-oidc-role] Always pin the exact repository AND branch or protected environment in the OIDC sub claim. [src:aws-oidc-role] [src:github-oidc-aws]

## Quick checks

```quarry-quick
- id: cloud-and-devops/security-observability-sre-and-finops/iam-oidc-secrets-and-supply-chain/qc-oidc-benefit
  q: How does OIDC workload federation differ from storing an IAM access key and secret key inside CI environment variables?
  a: AWS STS exchanges a CI-issued OIDC token for temporary credentials after checking the role's trust conditions (such as repository and branch), removing the need to store a long-lived AWS key in CI.
  why: CI then stores no long-lived cloud key that could leak, and a leaked temporary credential soon expires.
  cite: github-oidc-aws
- id: cloud-and-devops/security-observability-sre-and-finops/iam-oidc-secrets-and-supply-chain/qc-sbom-role
  q: A zero-day vulnerability is announced in an open-source compression library. What does an SBOM inventory record that teams query to find affected deployments?
  a: Teams query stored SBOMs for the affected library versions and match the resulting image digests to the deployment inventory without inspecting running hosts.
  why: Complete, current SBOMs record the transitive packages and versions included in each release artifact.
  cite: eks-image-security
- id: cloud-and-devops/security-observability-sre-and-finops/iam-oidc-secrets-and-supply-chain/qc-env-secrets
  q: Why should a production database password not be passed in Dockerfile ENV DB_PASS=... even in a private registry?
  a: Docker stores Dockerfile ENV values in the image configuration, so anyone who can pull the image can inspect that configuration and recover the plaintext password.
  why: Secrets should be injected at runtime from an audited secrets manager rather than baked into images.
  cite: docker-secrets-in-env
```
