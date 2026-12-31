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
    title: 'AWS Well-Architected Framework: REL13-BP01 Define recovery objectives for downtime and data loss'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel13-bp01.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-backup-recovery-tests
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: REL09-BP04 Perform periodic recovery of the data to verify backup integrity and processes'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel09-bp04.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-restore-testing
    publisher: Amazon Web Services
    title: 'AWS Backup Developer Guide: Restore testing'
    url: https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-chaos-engineering
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: REL12-BP04 Test resilience using chaos engineering'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel12-bp04.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: azure-disaster-recovery
    publisher: Microsoft
    title: 'Azure Well-Architected Framework: Develop a disaster recovery plan for multi-region deployments'
    url: https://learn.microsoft.com/en-us/azure/well-architected/design-guides/disaster-recovery
    accessed: "2026-12-24"
    license: All rights reserved
  - id: google-sre-embracing-risk
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering, chapter 3: Embracing Risk'
    url: https://sre.google/sre-book/embracing-risk/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: google-sre-toil
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering, chapter 5: Eliminating Toil'
    url: https://sre.google/sre-book/eliminating-toil/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: google-sre-availability-table
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering, appendix A: Availability Table'
    url: https://sre.google/sre-book/availability-table/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: google-sre-implementing-slos
    publisher: Google / O'Reilly Media
    title: 'The Site Reliability Workbook, chapter 2: Implementing SLOs'
    url: https://sre.google/workbook/implementing-slos/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: google-sre-alerting-on-slos
    publisher: Google / O'Reilly Media
    title: 'The Site Reliability Workbook, chapter 5: Alerting on SLOs'
    url: https://sre.google/workbook/alerting-on-slos/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: google-sre-incident-response
    publisher: Google / O'Reilly Media
    title: 'The Site Reliability Workbook, chapter 9: Incident Response'
    url: https://sre.google/workbook/incident-response/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: google-sre-workbook-postmortem
    publisher: Google / O'Reilly Media
    title: 'The Site Reliability Workbook, chapter 10: Postmortem Culture: Learning from Failure'
    url: https://sre.google/workbook/postmortem-culture/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: gcp-slo-concepts
    publisher: Google Cloud
    title: 'Google Cloud Observability documentation: Concepts in service monitoring'
    url: https://docs.cloud.google.com/stackdriver/docs/solutions/slo-monitoring
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: gcp-setting-slos
    publisher: Google Cloud
    title: 'Google Cloud Blog: Setting SLOs: a step-by-step guide'
    url: https://cloud.google.com/blog/products/management-tools/practical-guide-to-setting-slos
    accessed: "2026-12-24"
    license: All rights reserved
  - id: atlassian-postmortem
    publisher: Atlassian
    title: 'Atlassian: Incident Postmortem: Process and Best Practices'
    url: https://www.atlassian.com/incident-management/postmortem
    accessed: "2026-12-24"
    license: All rights reserved
---

# SLOs, error budgets and incidents

## In plain words

Site Reliability Engineering turns reliability into a measurable engineering budget using SLIs (measured indicators), SLOs (internal targets), and error budgets (100 percent minus the SLO), [src:google-sre-implementing-slos] [src:google-sre-slo] paired with toil tracking, [src:google-sre-toil] structured incident command, [src:google-sre-incident-response] blameless postmortems, [src:google-sre-postmortem] chaos drills, [src:aws-chaos-engineering] and regularly tested backups meeting explicit RTO and RPO targets. [src:aws-backup-recovery-tests]

An SLI turns raw golden-signal telemetry into a user-facing measurement, often the ratio of good events to valid events, and multi-window burn-rate alerts page when error consumption crosses a configured burn-rate threshold. [src:gcp-setting-slos] [src:google-sre-alerting-on-slos] In a 30-day window (43,200 minutes), an availability SLO that counts time up allows 43.2 minutes of downtime at 99.9 percent, whereas 99.95 percent cuts that budget in half to 21.6 minutes. [src:google-sre-availability-table] [src:gcp-slo-concepts] An SLA is an agreement with the service's users, often a contract with customers, that sets commitments and sometimes remedies if they are missed. It is typically looser than the internal SLO, so the internal budget triggers engineering action before the SLA is broken. [src:google-sre-slo] [src:gcp-slo-concepts] When a service has used up its error budget, a typical policy pauses risky feature rollouts and puts engineering time into reliability. [src:google-sre-embracing-risk] [src:google-sre-implementing-slos]

During major outages, an incident commander coordinates triage and user communications while technical responders mitigate first and diagnose second. [src:google-sre-incident-response] Afterward, teams commonly run a blameless postmortem that examines missing system guardrails rather than blaming individuals, recording concrete tracked action items with owners. [src:google-sre-postmortem] [src:google-sre-workbook-postmortem] Finally, backups are verified by testing restores on schedule against Recovery Point Objective (RPO: how far back in time the recovery point can be, representing the acceptable data-loss window) and Recovery Time Objective (RTO: the longest acceptable time from the interruption until service is back). [src:aws-backup-recovery-tests] [src:aws-well-architected]

## Picture

```quarry-visual
caption: Raising a time-based availability target from 99.9 percent to 99.95 percent halves the 30-day error budget from 43.2 to 21.6 minutes (without adding another consecutive nine). [src:google-sre-availability-table] [src:google-sre-slo]
alt: 'Bar chart of 30-day error budget in minutes by SLO target: 99% gives 432 minutes, 99.5% gives 216 minutes, 99.9% gives 43.2 minutes, and 99.95% gives 21.6 minutes. [src:google-sre-availability-table]'
text: Setting an unnecessarily strict SLO shrinks the allowed error budget for deployments and experiments over the 30-day window. [src:google-sre-embracing-risk] [src:gcp-slo-concepts]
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
  alt: 'Bar chart showing 30-day error budgets in minutes: 99% is 432, 99.5% is 216, 99.9% is 43.2, and 99.95% is 21.6. [src:google-sre-availability-table]'
```

![Bar chart showing 30-day error budgets in minutes: 99% is 432, 99.5% is 216, 99.9% is 43.2, and 99.95% is 21.6.](./assets/diagrams/slos-error-budgets-and-postmortems-picture-1.svg)

## Why it works

Aiming for 100 percent reliability leaves zero error budget for deployments or maintenance, [src:gcp-slo-concepts] and tighter availability targets require progressively more redundancy and operational engineering. [src:google-sre-embracing-risk] Blameless postmortems document system gaps for follow-up fixes, [src:google-sre-postmortem] and scheduled restore drills test whether backup files, keys, and procedures can restore service within target windows. [src:aws-backup-recovery-tests] [src:aws-restore-testing]

## The rule

Define user-facing SLIs and realistic SLOs, [src:google-sre-slo] tie release velocity to remaining error budget, [src:google-sre-embracing-risk] run blameless postmortems that document systemic gaps, [src:google-sre-postmortem] and verify backup restores regularly against explicit RTO and RPO targets. [src:aws-backup-recovery-tests]

## How to do it

1. Pick a few user-facing SLIs (such as proportion of HTTP requests returning non-5xx at or below 250 ms) and set a realistic 30-day SLO tighter than any customer SLA. [src:google-sre-slo] [src:gcp-setting-slos] [src:gcp-slo-concepts]
2. Write an explicit error-budget policy agreed by engineering and product stating what pauses when remaining budget hits zero. [src:google-sre-implementing-slos]
3. Assign an incident commander during severe outages to keep mitigation moving and publish clear status updates, [src:google-sre-incident-response] then write a blameless postmortem within 48 hours. [src:atlassian-postmortem] [src:google-sre-postmortem]
4. Schedule automated quarterly backup restore drills [src:azure-disaster-recovery] [src:aws-backup-recovery-tests] and controlled fault-injection (chaos) tests in staging to compare real recovery time and data loss with the RTO and RPO. [src:aws-chaos-engineering] [src:aws-backup-recovery-tests]

## Worked example

```quarry-example
- id: cloud-and-devops/security-observability-sre-and-finops/slos-error-budgets-and-postmortems/slo-error-budget-math
  title: "30-day request-based SLO error budget record and DR restore drill"
  code: |-
    service: checkout-api
    sli: "good_requests (status != 5xx AND latency <= 250ms) / valid_requests"
    slo_target: 0.999   # 99.9% over rolling 30 days
    sla_contract: 0.995 # contract with customers
    monthly_traffic: 10000000 # 10M valid requests
    error_budget:
      allowed_bad_requests: 10000  # 0.1% of 10M
      policy_at_zero: "Freeze non-urgent feature releases; prioritize reliability fixes"
    incident_review:
      postmortem_policy: "blameless_postmortem_with_action_items"
    disaster_recovery:
      rpo_target_min: 5   # point-in-time WAL archive every 5m
      rto_target_min: 30  # from interruption to verified service
      recurring_drill_cadence: "quarterly"
      last_restore_drill: "2026-12-01 (interruption to verified service: 18m, data lost: 2m -> PASS)"
  stdin: ""
  output: ""
  text: This static YAML record produces no runtime output. It defines a request-based SLI (non-5xx with latency <= 250 ms), a 99.9 percent 30-day SLO yielding a 10,000-request error budget across 10 million valid requests, a blameless postmortem policy with tracked action items, and explicit 5-minute RPO and 30-minute RTO targets verified on a quarterly recurring restore-drill cadence. As a manual check against this record, assuming all other valid requests (including all non-5xx responses) met the 250 ms latency threshold with zero previous consumption, 4,200 5xx failures use 4,200 / 10,000 = 42 percent of the budget, leaving 5,800 bad requests (58 percent), and the drill's 18 minutes from the simulated interruption to verified service (RTO target 30 minutes) and 2 minutes of lost data (RPO target 5 minutes) both meet their targets.
```

## Trace

```quarry-trace
caption: Distinguish core SRE reliability and disaster-recovery concepts by definition and decision rule.
columns:
- Concept
- Exact meaning
- Operational decision it drives
rows:
- cells:
  - SLI vs SLO vs SLA
  - Metric vs goal vs agreement
  - SLO governs internal action; SLA governs what users were promised
  text: When the SLO is missed, your own team changes its plans. When the SLA is missed, users may be owed a remedy. [src:google-sre-slo] [src:gcp-slo-concepts]
- cells:
  - Error budget
  - "1 minus the good-event SLO target fraction over the defined measurement window"
  - Team's error-budget policy determines when to pause and resume risky releases
  text: At 99.9 percent, one valid request in a thousand may be bad before the budget is used up. [src:gcp-slo-concepts] [src:google-sre-implementing-slos]
- cells:
  - Blameless postmortem
  - System-focused incident review
  - Documents timeline and missing guardrails
  text: People who fear blame can leave facts out, and the missing guardrail then stays missing. [src:google-sre-postmortem]
- cells:
  - RPO vs RTO
  - Max data-loss window vs max time from interruption to restored service
  - Sets backup frequency and restore drill bar
  text: One backup an hour cannot meet a five-minute RPO, and a restore that takes a day cannot meet a one-hour RTO. [src:aws-backup-recovery-tests] [src:azure-disaster-recovery]
```

## The trap

Taking automated nightly database snapshots without ever testing a full restore into a clean environment gives false confidence: corrupt dumps, missing KMS encryption keys, or restores slower than the target can stay hidden until someone tries to restore. [src:aws-backup-recovery-tests] [src:aws-restore-testing] Treat untested backups as nonexistent and schedule routine restore drills. [src:azure-disaster-recovery] [src:aws-backup-recovery-tests]

## Quick checks

```quarry-quick
- id: cloud-and-devops/security-observability-sre-and-finops/slos-error-budgets-and-postmortems/qc-budget-math
  q: A service defines its request-based SLI as good requests (non-5xx and within its latency threshold) divided by total valid requests, and handles 5,000,000 valid requests per month under a 99.9 percent SLO. How many bad requests (combining 5xx errors and slow responses above the latency threshold) make up its monthly error budget?
  a: "5,000 bad requests in total across errors and slow responses (0.1 percent, or 0.001 times 5,000,000)."
  why: For a request-based SLI that includes both status and latency criteria, both failed requests and slow successful requests count as bad events, and the error budget equals (1 - SLO) multiplied by total valid requests in the measurement window.
  cite: gcp-slo-concepts
- id: cloud-and-devops/security-observability-sre-and-finops/slos-error-budgets-and-postmortems/qc-rpo-vs-rto
  q: What is the difference between RPO and RTO when designing a database backup plan?
  a: RPO (Recovery Point Objective) is the acceptable data-loss window describing how far back in time the recovery point can be, while RTO (Recovery Time Objective) is the longest acceptable time from the interruption until service is back, including detection and decisions.
  why: RPO sets how often to back up or replicate. RTO sets how fast detection, decision, and restore together have to be.
  cite: aws-well-architected
- id: cloud-and-devops/security-observability-sre-and-finops/slos-error-budgets-and-postmortems/qc-blameless
  q: Why do SRE teams practice blameless postmortems even when an engineer ran the command that triggered an outage?
  a: A blameless postmortem asks participants to document the incident timeline, contributing system conditions, and missing guardrails (such as peer review, dry runs, or automated limits) rather than attributing fault to an individual.
  why: The next person can make the same slip until the system makes it harder.
  cite: google-sre-postmortem
```
