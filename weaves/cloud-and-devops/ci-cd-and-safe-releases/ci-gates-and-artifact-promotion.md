---
id: b76066b6-254f-5abf-9c5a-5a74a9f5413a
slug: ci-gates-and-artifact-promotion
title: CI gates and artifact promotion
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/ci-cd-and-safe-releases/ci-gates-and-artifact-promotion
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: humble-farley
    publisher: Pearson / Addison-Wesley
    title: 'Jez Humble and David Farley: Continuous Delivery: Deployment Pipelines'
    url: https://www.pearson.com/en-us/subject-catalog/p/continuous-delivery-reliable-software-releases-through-build-test-and-deployment-automation/P200000009113/9780321601919
    accessed: "2026-12-09"
  - id: twelve-factor
    publisher: Twelve-Factor.net
    title: 'The Twelve-Factor App: Build, Release, Run and Config'
    url: https://12factor.net/
    accessed: "2026-12-09"
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: Operational Excellence Pillar'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html
    accessed: "2026-12-09"
---

# CI gates and artifact promotion

## In plain words

A deployment pipeline checks changes with automated gates, builds one immutable artifact per release candidate on main, and promotes that cryptographic digest from staging to production while injecting environment-specific configuration at runtime via environment variables or a secrets manager. [src:humble-farley] [src:twelve-factor]

Automated CI gates run expected-result unit checks on every pull request and main push so failing checks halt the pipeline before an artifact is promoted to staging. Following the Twelve-Factor separation of build, release, and run stages, the build step compiles dependencies into a frozen package, the release step pairs that package with an environment's configuration variables or secrets manager values, and the run step executes it without modifying code. [src:twelve-factor] [src:humble-farley]

After checks pass on main, the pipeline builds a single multi-stage container image, pushes it with a commit-SHA tag, and records the resulting immutable SHA-256 digest. Staging and production then deploy using that recorded digest rather than rebuilding from Git, so upstream packages are not re-resolved between staging verification and production deployment. [src:humble-farley] [src:aws-well-architected]

## Picture

```quarry-visual
caption: Build once after commit checks pass, then promote the exact SHA-256 digest from staging to production. [src:humble-farley]
alt: Left-to-right flowchart naming the nodes Git Commit, CI Gates, Image @sha256, Staging (via Stage cfg), and Production (via Smoke OK). [src:humble-farley]
text: Environment config changes between staging and production, but the underlying image digest never rebuilds. [src:twelve-factor]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Git[Git Commit] --> CI[CI Gates]
        CI --> Art[(Image @sha256)]
        Art -->|Stage cfg| Stg[Staging]
        Stg -->|Smoke OK| Prod[Production]
    title: Build-once artifact promotion
  alt: Flowchart from Git Commit to CI Gates to Image @sha256, then with Stage cfg to Staging, and on Smoke OK to Production. [src:humble-farley]
```

![Flowchart from Git Commit to CI Gates to Image @sha256, then with Stage cfg to Staging, and on Smoke OK to Production.](./assets/diagrams/ci-gates-and-artifact-promotion-picture-1.svg)

## Why it works

Rebuilding code separately for staging and production can pull floating package versions or compiler updates between runs, so staging and production do not test the same binary. Running automated gates on pull requests and main pushes reports test results on each change instead of deferring integration checks until large batched merges. [src:humble-farley]

## The rule

Run fast deterministic lint and unit gates on pull requests and main pushes, build one immutable artifact per passing main push, inject environment config at runtime, and promote across environments by content digest rather than mutable tags. [src:humble-farley] [src:twelve-factor]

## How to do it

1. Configure a commit-stage CI workflow triggered on every pull request and main push to run linting, typechecks, and unit tests. [src:humble-farley]
2. Build a single container image once checks pass on main and record its immutable registry digest (image@sha256:...). [src:twelve-factor]
3. Deploy that exact digest to staging with staging environment variables and run automated smoke checks against it. [src:humble-farley]
4. Promote the identical digest to production via an approval gate or automated check without re-running docker build. [src:aws-well-architected]

## Worked example

```quarry-example
- id: cloud-and-devops/ci-cd-and-safe-releases/ci-gates-and-artifact-promotion/ci-promote-pipeline
  title: CI pipeline building once and promoting an immutable image digest
  code: |-
    name: release-pipeline
    on:
      pull_request:
      push:
        branches: [main]
    jobs:
      test:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
          - run: npm ci --ignore-scripts
          - run: npm run lint
          - run: npm run typecheck
          - run: npm test
      build:
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        runs-on: ubuntu-latest
        needs: test
        outputs:
          digest: ${{ steps.push.outputs.digest }}
        steps:
          - uses: actions/checkout@v4
          - uses: docker/login-action@v3
            with:
              registry: registry.example
              username: ${{ vars.REG_USER }}
              password: ${{ secrets.REG_TOKEN }}
          - id: push
            run: |
              docker buildx build --push --metadata-file /tmp/meta.json \
                -t registry.example/api:${GITHUB_SHA} .
              echo "digest=$(jq -r '.["containerimage.digest"]' /tmp/meta.json)" >> "$GITHUB_OUTPUT"
      deploy-staging:
        runs-on: ubuntu-latest
        needs: build
        steps:
          - uses: actions/checkout@v4
          - run: ./scripts/deploy.sh --env staging --config config/staging.env --image registry.example/api@${{ needs.build.outputs.digest }}
          - run: curl -fsS https://staging.api.example/healthz
      deploy-prod:
        runs-on: ubuntu-latest
        needs: [build, deploy-staging]
        steps:
          - uses: actions/checkout@v4
          - run: ./scripts/deploy.sh --env prod --config config/prod.env --image registry.example/api@${{ needs.build.outputs.digest }}
  stdin: ""
  output: |-
    Illustrative GitHub Actions job log output on a passing push to main (YAML alone emits no output until executed by a runner): [src:humble-farley] [src:twelve-factor]
    [test] npm ci --ignore-scripts -> added 214 packages
    [test] npm run lint && npm run typecheck && npm test -> 142 passed, 0 failed
    [build] docker buildx build --push -t registry.example/api:9f3a1c2 ... -> pushed
    [build] digest=sha256:7d4e9b2a1c8f0e6d5a4b3c2d1e0f9a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f
    [deploy-staging] ./scripts/deploy.sh --env staging --config config/staging.env --image registry.example/api@sha256:7d4e...3e2f -> ok
    [deploy-staging] curl -fsS https://staging.api.example/healthz -> {"status":"ok"}
    [deploy-prod] ./scripts/deploy.sh --env prod --config config/prod.env --image registry.example/api@sha256:7d4e...3e2f -> ok
  text: The workflow runs linting, type checking, and unit tests on every pull request and main push, authenticates to the registry on passing main pushes to build and push a commit-SHA tag while recording its immutable digest, and deploys that identical digest with separate staging and production environment configs without rebuilding. The illustrative log summary shows the expected outputs from npm, docker buildx, deploy.sh, and curl when the repository scripts, config files, and registry credentials are present. [src:humble-farley] [src:twelve-factor]
```

## Trace

```quarry-trace
caption: Compare mutable tag workflows against digest-based artifact promotion. [src:humble-farley] [src:twelve-factor]
columns:
- Pipeline practice
- What ships to prod
- Operational consequence
rows:
- cells:
  - Deploy tag :latest
  - Image resolved or reused for :latest under pull policy
  - Nodes can run mismatched builds
  text: Production ships whichever image each node resolves or reuses for :latest under its pull policy; a node can reuse a cached image after the tag moves while newer nodes pull the updated image. [src:humble-farley]
- cells:
  - Rebuild in prod job
  - Fresh compile from Git
  - Floating dependency may break prod
  text: Rebuilding bypasses promotion of the tested artifact and may produce a different binary than staging tested, even though a reproducible rebuild can produce identical bytes. [src:humble-farley]
- cells:
  - Bake .env into image
  - Hard-coded stage or prod URLs
  - Can block cross-env promotion unless overridden at runtime
  text: Baked-in environment-specific URLs can prevent the same image from working across environments unless runtime configuration overrides them, breaking Twelve-Factor separation of code artifact and runtime config. [src:twelve-factor]
- cells:
  - Promote @sha256 digest
  - Content-addressed digest from staging
  - Same immutable reference across envs
  text: Both staging and production reference the same immutable SHA-256 digest rather than resolving a mutable tag. [src:humble-farley]
```

## The trap

Deploying the mutable :latest tag makes rollbacks ambiguous and causes mixed versions whenever an autoscaler launches new instances after another commit pushes :latest. Always deploy pinned content digests (@sha256:...) or immutable commit-SHA tags tied to a recorded digest. [src:humble-farley]

## Quick checks

```quarry-quick
- id: cloud-and-devops/ci-cd-and-safe-releases/ci-gates-and-artifact-promotion/qc-build-once
  q: Why should a production deployment job promote the container digest already built for staging instead of running docker build again?
  a: Rebuilding can pull changed upstream packages or base layers, meaning production receives an artifact that staging never tested.
  why: Build-once, deploy-many means staging and production pull the same artifact digest instead of compiling separate binaries.
  cite: humble-farley
- id: cloud-and-devops/ci-cd-and-safe-releases/ci-gates-and-artifact-promotion/qc-config-separation
  q: If the same container image runs in both staging and production, where should the production database URL come from?
  a: Injected at runtime via environment configuration or a secrets manager, never baked into the image.
  why: The Twelve-Factor App separates immutable build artifacts from environment-specific configuration.
  cite: twelve-factor
- id: cloud-and-devops/ci-cd-and-safe-releases/ci-gates-and-artifact-promotion/qc-latest-tag
  q: What can happen during an autoscaling event if a cluster deploys api:latest instead of api@sha256:...?
  a: New replicas may pull a different image version than existing replicas if another push overwrote the :latest tag.
  why: Mutable tags can move between pulls, whereas a content digest names one immutable image manifest.
  cite: humble-farley
```
