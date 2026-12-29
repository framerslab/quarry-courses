---
id: "30f57367-7478-5811-bae9-a75052146198"
slug: slos-error-budgets-and-postmortems
title: SLOs, error budgets and incidents
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/security-observability-sre-and-finops/slos-error-budgets-and-postmortems
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: google-sre-slo
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering: Service Level Objectives and Error Budgets'
    url: https://sre.google/sre-book/service-level-objectives/
    accessed: "2026-12-09"
  - id: google-sre-postmortem
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering: Postmortem Culture and Managing Incidents'
    url: https://sre.google/sre-book/postmortem-culture/
    accessed: "2026-12-09"
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: Disaster Recovery and Backup Testing'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html
    accessed: "2026-12-09"
---

# SLOs, error budgets and incidents

## In plain words

Site Reliability Engineering turns reliability into a measurable engineering budget using SLIs (measured ratios), SLOs (internal targets), and error budgets (100 percent minus the SLO), paired with toil tracking, structured incident command, blameless postmortems, chaos drills, and regularly tested backups meeting explicit RTO and RPO targets. [src:google-sre-slo] [src:google-sre-postmortem]

An SLI turns raw golden-signal telemetry into a user-facing ratio of good events over valid events, and multi-window burn-rate alerts page when error consumption crosses a configured burn-rate threshold. In a 30-day window (43,200 minutes), a 99.9 percent availability SLO allows 43.2 minutes of error budget, whereas 99.95 percent cuts the budget in half to 21.6 minutes. An SLA is an external legal contract setting contractual service commitments (and sometimes remedies if missed), typically looser than the internal SLO so the internal budget triggers engineering action before contractual thresholds are reached. When a service exhausts its monthly error budget, teams pause risky feature rollouts and invest sprint capacity in reliability, rollbacks, and backup restore drills. [src:google-sre-slo]

During major outages, an incident commander coordinates triage and user communications while technical responders mitigate first and diagnose second. Afterward, teams commonly run a blameless postmortem that examines missing system guardrails rather than blaming individuals, recording concrete tracked action items with owners. Finally, backups are verified by testing restores on schedule against Recovery Point Objective (RPO: how far back in time the recovery point can be, representing the acceptable data-loss window) and Recovery Time Objective (RTO: maximum acceptable restore duration). [src:google-sre-postmortem] [src:aws-well-architected]

## Picture

```quarry-visual
caption: Raising the availability target from 99.9 percent to 99.95 percent halves the 30-day error budget from 43.2 to 21.6 minutes (without adding another consecutive nine). [src:google-sre-slo]
alt: 'Bar chart of 30-day error budget in minutes by SLO target: 99% gives 432 minutes, 99.5% gives 216 minutes, 99.9% gives 43.2 minutes, and 99.95% gives 21.6 minutes. [src:google-sre-slo]'
text: Setting an unnecessarily strict SLO shrinks the allowed error budget for deployments and experiments over the 30-day window. [src:google-sre-slo]
drawing:
  kind: vega_lite
  params:
    spec:
      title: "30-day error budget by SLO (min)"
      data:
        values:
        - slo: "99%"
          mins: 432
        - slo: "99.5%"
          mins: 216
        - slo: "99.9%"
          mins: 43.2
        - slo: "99.95%"
          mins: 21.6
      mark: bar
      encoding:
        x:
          field: slo
          type: nominal
          title: Availability SLO
        "y":
          field: mins
          type: quantitative
          title: Budget (min)
  alt: 'Bar chart showing 30-day error budgets in minutes: 99% is 432, 99.5% is 216, 99.9% is 43.2, and 99.95% is 21.6. [src:google-sre-slo]'
```

![Bar chart showing 30-day error budgets in minutes: 99% is 432, 99.5% is 216, 99.9% is 43.2, and 99.95% is 21.6.](./assets/diagrams/slos-error-budgets-and-postmortems-picture-1.svg)

## Why it works

Aiming for 100 percent reliability leaves zero error budget for deployments or maintenance, and tighter availability targets require progressively more redundancy and operational engineering. Blameless postmortems document system gaps for follow-up fixes, and scheduled restore drills test whether backup files, keys, and procedures can restore service within target windows. [src:google-sre-slo] [src:google-sre-postmortem]

## The rule

Define user-facing SLIs and realistic SLOs, tie release velocity to remaining error budget, run blameless postmortems that document systemic gaps, and verify backup restores regularly against explicit RTO and RPO targets. [src:google-sre-slo] [src:google-sre-postmortem]

## How to do it

1. Pick 2 to 3 user-facing SLIs (such as proportion of HTTP requests returning non-5xx at or below 250 ms) and set a realistic 30-day SLO tighter than any customer SLA. [src:google-sre-slo]
2. Write an explicit error-budget policy agreed by engineering and product stating what pauses when remaining budget hits zero. [src:google-sre-slo]
3. Assign an incident commander during severe outages to keep mitigation moving and publish clear status updates, then write a blameless postmortem within 48 hours. [src:google-sre-postmortem]
4. Schedule automated quarterly backup restore drills and controlled fault-injection (chaos) tests in staging to measure real RTO and RPO. [src:aws-well-architected]

## Worked example

```quarry-example
- id: cloud-and-devops/security-observability-sre-and-finops/slos-error-budgets-and-postmortems/slo-error-budget-math
  title: "30-day request-based SLO error budget record and DR restore drill"
  code: |-
    service: checkout-api
    sli: "good_requests (status != 5xx AND latency <= 250ms) / valid_requests"
    slo_target: 0.999   # 99.9% over rolling 30 days
    sla_contract: 0.995 # external legal commitment
    monthly_traffic: 10000000 # 10M valid requests
    error_budget:
      allowed_bad_requests: 10000  # 0.1% of 10M
      policy_at_zero: "Freeze non-urgent feature releases; prioritize reliability fixes"
    incident_review:
      postmortem_policy: "blameless_postmortem_with_action_items"
    disaster_recovery:
      rpo_target_min: 5   # point-in-time WAL archive every 5m
      rto_target_min: 30  # full restore + smoke verification
      recurring_drill_cadence: "quarterly"
      last_restore_drill: "2026-12-01 (measured RTO: 18m, RPO: 2m -> PASS)"
  stdin: ""
  output: ""
  text: This static YAML record produces no runtime output. It defines a request-based SLI (non-5xx with latency <= 250 ms), a 99.9 percent 30-day SLO yielding a 10,000-request error budget across 10 million valid requests, a blameless postmortem policy with tracked action items, and explicit 5-minute RPO and 30-minute RTO targets verified on a quarterly recurring restore-drill cadence. As a manual check against this record, assuming all other valid requests (including all non-5xx responses) met the 250 ms latency threshold with zero previous consumption, 4,200 5xx failures use 4,200 / 10,000 = 42 percent of the budget, leaving 5,800 bad requests (58 percent), and the recorded 18-minute restore (RTO target 30 minutes) and 2-minute archive lag (RPO target 5 minutes) both meet their targets. [src:google-sre-slo] [src:google-sre-postmortem] [src:aws-well-architected]
```

## Trace

```quarry-trace
caption: Distinguish core SRE reliability and disaster-recovery concepts by definition and decision rule. [src:google-sre-slo] [src:google-sre-postmortem]
columns:
- Concept
- Exact meaning
- Operational decision it drives
rows:
- cells:
  - SLI vs SLO vs SLA
  - Metric vs goal vs contract
  - SLO governs internal action; SLA governs external commitments
  text: An SLI measures observed behavior; an SLO sets the internal target; an SLA sets contractual service commitments and may specify remedies if those commitments are missed. [src:google-sre-slo]
- cells:
  - Error budget
  - "1 minus the good-event SLO target fraction over the defined measurement window"
  - Team's error-budget policy determines when to pause and resume risky releases
  text: For an SLO expressed as a target fraction of good events, the allowed fraction of bad events is 1 minus that target over the defined measurement window (for example, 30 days); the team's error-budget policy determines when to pause and resume risky releases based on remaining budget. [src:google-sre-slo]
- cells:
  - Blameless postmortem
  - System-focused incident review
  - Documents timeline and missing guardrails
  text: Focuses post-incident reviews on systemic conditions and follow-up actions rather than punishing individuals. [src:google-sre-postmortem]
- cells:
  - RPO vs RTO
  - Max data-loss window vs max restore time
  - Sets backup frequency and restore drill bar
  text: Untested backups are assumptions, not verified recovery plans. [src:aws-well-architected]
```

## The trap

Taking automated nightly database snapshots without ever testing a full restore into a clean environment gives false confidence: corrupt dumps, missing KMS encryption keys, or broken migration order are commonly discovered only during a real catastrophe. Treat untested backups as nonexistent and schedule routine restore drills. [src:aws-well-architected]

## Quick checks

```quarry-quick
- id: cloud-and-devops/security-observability-sre-and-finops/slos-error-budgets-and-postmortems/qc-budget-math
  q: A service defines its request-based SLI as good requests (non-5xx and within its latency threshold) divided by total valid requests, and handles 5,000,000 valid requests per month under a 99.9 percent SLO. How many bad requests (combining 5xx errors and slow responses above the latency threshold) make up its monthly error budget?
  a: "5,000 bad requests in total across errors and slow responses (0.1 percent, or 0.001 times 5,000,000)."
  why: For a request-based SLI that includes both status and latency criteria, both failed requests and slow successful requests count as bad events, and the error budget equals (1 - SLO) multiplied by total valid requests in the measurement window.
  cite: google-sre-slo
- id: cloud-and-devops/security-observability-sre-and-finops/slos-error-budgets-and-postmortems/qc-rpo-vs-rto
  q: What is the difference between RPO and RTO when designing a database backup plan?
  a: RPO (Recovery Point Objective) is the acceptable data-loss window describing how far back in time the recovery point can be, while RTO (Recovery Time Objective) is the maximum acceptable time to restore service.
  why: RPO governs backup/WAL replication frequency; RTO governs restore automation speed.
  cite: aws-well-architected
- id: cloud-and-devops/security-observability-sre-and-finops/slos-error-budgets-and-postmortems/qc-blameless
  q: Why do SRE teams practice blameless postmortems even when an engineer ran the command that triggered an outage?
  a: A blameless postmortem asks participants to document the incident timeline, contributing system conditions, and missing guardrails (such as peer review, dry runs, or automated limits) rather than attributing fault to an individual.
  why: Documenting systemic gaps guides engineering follow-up work on tooling, review gates, and blast-radius limits.
  cite: google-sre-postmortem
```
