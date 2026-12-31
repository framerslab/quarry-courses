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
    publisher: Pearson / InformIT
    title: 'Jez Humble and David Farley: Continuous Delivery, chapter 5: Deployment Pipeline Practices'
    url: https://www.informit.com/articles/article.aspx?p=1621865&seqNum=3
    accessed: "2026-12-24"
    license: All rights reserved
  - id: humble-farley-commit-stage
    publisher: Pearson / InformIT
    title: 'Jez Humble and David Farley: Continuous Delivery, chapter 5: The Commit Stage'
    url: https://www.informit.com/articles/article.aspx?p=1621865&seqNum=4
    accessed: "2026-12-24"
    license: All rights reserved
  - id: humble-farley-pipeline
    publisher: Pearson / InformIT
    title: 'Jez Humble and David Farley: Continuous Delivery, chapter 5: What Is a Deployment Pipeline?'
    url: https://www.informit.com/articles/article.aspx?p=1621865&seqNum=2
    accessed: "2026-12-24"
    license: All rights reserved
  - id: twelve-factor
    publisher: "12factor.net"
    title: 'The Twelve-Factor App: III. Config'
    url: https://12factor.net/config
    accessed: "2026-12-24"
    license: All rights reserved
  - id: twelve-factor-build-release-run
    publisher: "12factor.net"
    title: 'The Twelve-Factor App: V. Build, release, run'
    url: https://12factor.net/build-release-run
    accessed: "2026-12-24"
    license: All rights reserved
  - id: swe-google-ci
    publisher: Google / O'Reilly Media
    title: 'Software Engineering at Google, chapter 23: Continuous Integration'
    url: https://abseil.io/resources/swe-book/html/ch23.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: kubernetes-images
    publisher: Kubernetes
    title: 'Kubernetes Documentation: Images'
    url: https://kubernetes.io/docs/concepts/containers/images/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: docker-image-digests
    publisher: Docker
    title: 'Docker Docs: Image digests'
    url: https://docs.docker.com/dhi/explore/security-concepts/digests/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: docker-best-practices
    publisher: Docker
    title: 'Docker Build: Building best practices'
    url: https://docs.docker.com/build/building/best-practices/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-ecs-container-images
    publisher: Amazon Web Services
    title: 'Amazon ECS Developer Guide: Best practices for Amazon ECS container images'
    url: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/container-considerations.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-sec02-bp03
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: SEC02-BP03 Store and use secrets securely'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/sec02-bp03.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: github-concurrency
    publisher: GitHub
    title: 'GitHub Docs: Control the concurrency of workflows and jobs'
    url: https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency
    accessed: "2026-12-28"
    license: All rights reserved
---

# CI gates and artifact promotion

## In plain words

A deployment pipeline checks changes with automated gates, builds one immutable artifact per release candidate on main, and promotes that cryptographic digest from staging to production while injecting environment-specific configuration at runtime via environment variables or a secrets manager. [src:humble-farley] [src:twelve-factor] [src:aws-sec02-bp03]

Automated CI gates run expected-result unit checks on pull requests and main pushes so failing checks halt the pipeline before an artifact is promoted to staging. [src:swe-google-ci] [src:humble-farley-pipeline] Following the Twelve-Factor separation of build, release, and run stages, the build step compiles dependencies into a frozen package, the release step pairs that package with an environment's configuration variables, and the run step executes it without modifying code, with secrets fetched from a secrets manager at runtime. [src:twelve-factor-build-release-run] [src:aws-sec02-bp03]

After checks pass on main, the pipeline builds a single multi-stage container image, [src:humble-farley-commit-stage] [src:docker-best-practices] pushes it with a commit-SHA tag, and records the resulting immutable SHA-256 digest. [src:aws-ecs-container-images] [src:docker-image-digests] Staging and production then deploy using that recorded digest rather than rebuilding from Git, so upstream packages are not re-resolved between staging verification and production deployment. [src:humble-farley] [src:docker-image-digests]

## Picture

```quarry-visual
caption: Build once after commit checks pass, then promote the exact SHA-256 digest from staging to production. [src:humble-farley] [src:humble-farley-commit-stage] [src:docker-image-digests]
alt: Left-to-right flowchart naming the nodes Git Commit, CI Gates, Image @sha256, Staging (via Stage cfg), and Production (via Smoke OK).
text: Environment config changes between staging and production, but the underlying image digest never rebuilds. [src:humble-farley] [src:swe-google-ci]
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
  alt: Flowchart from Git Commit to CI Gates to Image @sha256, then with Stage cfg to Staging, and on Smoke OK to Production.
```

![Flowchart from Git Commit to CI Gates to Image @sha256, then with Stage cfg to Staging, and on Smoke OK to Production.](./assets/diagrams/ci-gates-and-artifact-promotion-picture-1.svg)

## Why it works

Rebuilding code separately for staging and production can pull floating package versions or compiler updates between runs, so staging and production do not test the same binary. [src:humble-farley] Running automated gates on pull requests and main pushes reports test results on each change instead of deferring integration checks until large batched merges. [src:swe-google-ci]

## The rule

Run fast deterministic lint and unit gates on pull requests and main pushes, [src:swe-google-ci] [src:humble-farley-commit-stage] build one immutable artifact per passing main push, [src:humble-farley] [src:humble-farley-commit-stage] inject environment config at runtime, and promote across environments by content digest rather than mutable tags. [src:twelve-factor] [src:kubernetes-images] [src:docker-image-digests]

## How to do it

1. Configure a commit-stage CI workflow triggered by pull requests and main pushes to run linting, typechecks, and unit tests. [src:humble-farley-commit-stage] [src:swe-google-ci]
2. Build a single container image once checks pass on main and record its immutable registry digest (image@sha256:...). [src:humble-farley-commit-stage] [src:kubernetes-images]
3. Deploy that exact digest to staging with staging environment variables, wait until it serves every staging request, and run automated smoke checks against it, one release at a time so that the checks test the digest you promote. [src:humble-farley] [src:twelve-factor]
4. Promote the identical digest to production via an approval gate or automated check without re-running docker build. [src:humble-farley] [src:humble-farley-pipeline]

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
    concurrency:
      group: release-${{ github.ref }}
      queue: max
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
          - run: ./scripts/deploy.sh --wait --env staging --config config/staging.env --image registry.example/api@${{ needs.build.outputs.digest }}
          - run: test "$(curl -fsS https://staging.api.example/healthz | jq -r .status)" = ok
      deploy-prod:
        runs-on: ubuntu-latest
        needs: [build, deploy-staging]
        steps:
          - uses: actions/checkout@v4
          - run: ./scripts/deploy.sh --wait --env prod --config config/prod.env --image registry.example/api@${{ needs.build.outputs.digest }}
  stdin: ""
  output: |-
    Illustrative GitHub Actions job log output on a passing push to main (YAML alone emits no output until executed by a runner):
    [test] npm ci --ignore-scripts -> added 214 packages
    [test] npm run lint && npm run typecheck && npm test -> 142 passed, 0 failed
    [build] docker buildx build --push -t registry.example/api:9f3a1c2 ... -> pushed
    [build] digest=sha256:7d4e9b2a1c8f0e6d5a4b3c2d1e0f9a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f
    [deploy-staging] ./scripts/deploy.sh --wait --env staging --config config/staging.env --image registry.example/api@sha256:7d4e...3e2f -> ok
    [deploy-staging] test "$(curl -fsS https://staging.api.example/healthz | jq -r .status)" = ok -> exit code 0
    [deploy-prod] ./scripts/deploy.sh --wait --env prod --config config/prod.env --image registry.example/api@sha256:7d4e...3e2f -> ok
  text: 'The workflow runs linting, type checking, and unit tests on pull requests and main pushes, authenticates to the registry on passing main pushes to build and push a commit-SHA tag while recording its immutable digest, and deploys that identical digest with separate staging and production environment configs without rebuilding. The team''s deploy.sh has to honor --wait by returning only when the new digest serves every request, or the smoke check could test the release before it. The concurrency group runs one main workflow at a time and queue: max keeps up to 100 later ones waiting, so no other push replaces the staging version before its smoke check, [src:github-concurrency] and the smoke check fails the job unless the health check answers with status ok. The illustrative log summary shows the expected outputs from npm, docker buildx, deploy.sh, and curl when the repository scripts, config files, and registry credentials are present.'
```

## Trace

```quarry-trace
caption: Compare mutable tag workflows against digest-based artifact promotion.
columns:
- Pipeline practice
- What ships to prod
- Operational consequence
rows:
- cells:
  - Deploy tag :latest
  - Image resolved or reused for :latest under pull policy
  - Nodes can run mismatched builds
  text: The tag alone then does not tell you which build a node runs, and rolling back to it is unclear too. [src:kubernetes-images]
- cells:
  - Rebuild in prod job
  - Fresh compile from Git
  - Floating dependency may break prod
  text: Rebuilding can bring in differences that the checks in staging never met. [src:humble-farley]
- cells:
  - Bake .env into image
  - Hard-coded stage or prod URLs
  - Can block cross-env promotion unless overridden at runtime
  text: Without such an override, each environment needs its own build, and production then runs an image that staging did not check. [src:humble-farley] [src:twelve-factor]
- cells:
  - Promote @sha256 digest
  - Content-addressed digest from staging
  - Same immutable reference across envs
  text: If someone pushes over the tag between the two deployments, the tag names the new image while the digest names the one that staging checked. [src:docker-image-digests]
```

## The trap

Deploying the mutable :latest tag makes rollbacks ambiguous and can cause mixed versions if an autoscaler launches new instances after another commit pushes :latest. [src:kubernetes-images] Always deploy pinned content digests (@sha256:...) or immutable commit-SHA tags tied to a recorded digest. [src:kubernetes-images] [src:aws-ecs-container-images]

## Quick checks

```quarry-quick
- id: cloud-and-devops/ci-cd-and-safe-releases/ci-gates-and-artifact-promotion/qc-build-once
  q: Why should a production deployment job promote the container digest already built for staging instead of running docker build again?
  a: Rebuilding can pull changed upstream packages or base layers, meaning production receives an artifact that staging never tested.
  why: What staging showed holds for the bytes it ran, and a rebuilt image can hold other bytes.
  cite: humble-farley
- id: cloud-and-devops/ci-cd-and-safe-releases/ci-gates-and-artifact-promotion/qc-config-separation
  q: If the same container image runs in both staging and production, where should the production database URL come from?
  a: Injected at runtime via environment configuration or a secrets manager, never baked into the image.
  why: With the URL outside the image, moving a release to the next environment changes only its configuration.
  cite: twelve-factor
- id: cloud-and-devops/ci-cd-and-safe-releases/ci-gates-and-artifact-promotion/qc-latest-tag
  q: What can happen during an autoscaling event if a cluster deploys api:latest instead of api@sha256:...?
  a: New replicas may pull a different image version than existing replicas if another push overwrote the :latest tag.
  why: Mutable tags can move between pulls, whereas a content digest names one immutable image manifest.
  cite: kubernetes-images
```
