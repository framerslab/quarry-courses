---
id: "7f378552-ca98-5ac3-8350-dd642a2d52cd"
slug: storage-statefulsets-and-autoscaling
title: Storage, StatefulSets and HPA
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/kubernetes-orchestration/storage-statefulsets-and-autoscaling
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: k8s-storage
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Persistent Volumes and StorageClasses'
    url: https://kubernetes.io/docs/concepts/storage/persistent-volumes/
    accessed: "2026-12-09"
  - id: k8s-hpa
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Horizontal Pod Autoscaling'
    url: https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/
    accessed: "2026-12-09"
  - id: cncf-cka
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'Certified Kubernetes Administrator (CKA) Curriculum: Storage and Workloads'
    url: https://www.cncf.io/training/certification/cka/
    accessed: "2026-12-09"
  - id: luksa-k8s
    publisher: Manning Publications
    title: 'Marko Luksa: Kubernetes in Action (2nd Edition)'
    url: https://www.manning.com/books/kubernetes-in-action-second-edition
    accessed: "2026-12-09"
---

# Storage, StatefulSets and HPA

## In plain words

Kubernetes supports durable and batch workloads alongside stateless APIs through PersistentVolumeClaims backed by StorageClasses, StatefulSets for stable network identity and per-replica disks, Jobs and CronJobs for run-to-completion tasks, and HorizontalPodAutoscalers (HPA) that adjust replica counts against CPU or custom metrics. [src:k8s-storage] [src:k8s-hpa]

As Docker named volumes decouple database files from disposable containers, PersistentVolumeClaims bind durable cloud disks across Pod restarts. A StorageClass provisions cloud block volumes dynamically on demand, and setting reclaimPolicy: Retain leaves the underlying PersistentVolume in Released state for manual recovery or cleanup when a claim is deleted rather than deleting it automatically. While Deployments scale interchangeable stateless Pods, StatefulSets give each replica a sticky ordinal name and dedicated PersistentVolumeClaim. [src:k8s-storage] [src:luksa-k8s]

For finite tasks such as database backups or nightly reports, Jobs and CronJobs run Pods to completion (with backoffLimit capping retries after failures and activeDeadlineSeconds available to bound runtime). For elastic web traffic, an HPA reads Pod resource metrics from the cluster metrics API (typically served by metrics-server) and computes desiredReplicas = ceil(currentReplicas * (currentMetric / targetMetric)) using the Pod's declared CPU requests as the denominator, adjusting replicas within minReplicas and maxReplicas bounds subject to scaling tolerance and stabilization policies; if containers omit resources.requests.cpu or metrics-server is unavailable, the HPA reports unknown utilization and cannot compute a CPU-based scaling target. [src:k8s-hpa] [src:cncf-cka]

## Picture

```quarry-visual
caption: In this illustrative chart, the HPA may add replicas when observed CPU utilization exceeds the 70 percent target by enough to meet its scaling tolerance, subject to replica bounds and scaling policies. [src:k8s-hpa]
alt: Illustrative line chart of sample average Pod CPU utilization across minutes 0 to 25, peaking at 92 percent at minute 15 and falling to 52 percent at minute 25, with a solid horizontal rule at the 70 percent target. [src:k8s-hpa]
text: The solid 70 percent rule marks the target utilization threshold; configurable stabilization windows delay scale-down actions after load drops. [src:k8s-hpa]
drawing:
  kind: vega_lite
  params:
    spec:
      title: Illustrative HPA CPU utilization vs target
      data:
        values:
        - min: 0
          cpu: 35
        - min: 5
          cpu: 55
        - min: 10
          cpu: 88
        - min: 15
          cpu: 92
        - min: 20
          cpu: 68
        - min: 25
          cpu: 52
      layer:
      - mark: line
        encoding:
          x:
            field: min
            type: quantitative
            title: Minutes
          "y":
            field: cpu
            type: quantitative
            title: Avg CPU (%)
      - mark: rule
        data:
          values:
          - cpu: 70
        encoding:
          "y":
            field: cpu
            type: quantitative
  alt: Illustrative line chart showing sample average Pod CPU utilization peaking at 92 percent at minute 15 and falling to 52 percent at minute 25, with a solid horizontal rule at the 70 percent target. [src:k8s-hpa]
```

![Illustrative line chart showing sample average Pod CPU utilization peaking at 92 percent at minute 15 and falling to 52 percent at minute 25, with a solid horizontal rule at the 70 percent target.](./assets/diagrams/storage-statefulsets-and-autoscaling-picture-1.svg)

## Why it works

Running a database inside a regular Deployment causes two replicas to fight over one disk or lose identity on restart, while running a HorizontalPodAutoscaler on Pods that forgot resources.requests.cpu silently breaks scaling because HPA cannot compute utilization percentages without a request baseline. [src:k8s-storage] [src:k8s-hpa]

## The rule

Use StatefulSets with volumeClaimTemplates for stateful clustered services, Jobs or CronJobs for finite tasks, and HPAs paired with accurate CPU requests and sane min/max replica limits. [src:k8s-storage] [src:k8s-hpa]

## How to do it

1. Request durable storage via a PersistentVolumeClaim referencing a cloud StorageClass, and use reclaimPolicy: Retain for irreplaceable data. [src:k8s-storage]
2. Choose a StatefulSet (paired with a headless ClusterIP: None Service) when replicas need stable hostnames like db-0 and db-1 plus isolated volumes. [src:luksa-k8s]
3. Use a Job or CronJob (with backoffLimit and concurrencyPolicy: Forbid) for schema migrations, batch exports, and scheduled cleanups. [src:cncf-cka]
4. Declare resources.requests.cpu on every container before attaching an HPA, and set maxReplicas to bound the maximum replica count the HPA can request. [src:k8s-hpa]

## Worked example

```quarry-example
- id: cloud-and-devops/kubernetes-orchestration/storage-statefulsets-and-autoscaling/hpa-and-pvc-manifest
  title: HorizontalPodAutoscaler math and dynamic PersistentVolumeClaim
  code: |-
    apiVersion: autoscaling/v2
    kind: HorizontalPodAutoscaler
    metadata: { name: orders-api-hpa }
    spec:
      scaleTargetRef:
        apiVersion: apps/v1
        kind: Deployment
        name: orders-api
      minReplicas: 2
      maxReplicas: 10
      metrics:
        - type: Resource
          resource:
            name: cpu
            target:
              type: Utilization
              averageUtilization: 70
    ---
    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata: { name: reports-data }
    spec:
      accessModes: [ReadWriteOnce]
      storageClassName: gp3-retain
      resources:
        requests: { storage: 20Gi }
  stdin: ""
  output: |-
    Illustrative HPA calculation and PVC request summary (actual scaling and volume provisioning depend on live cluster metrics and the gp3-retain StorageClass provisioner): [src:k8s-hpa] [src:k8s-storage]
    - Given currentReplicas=3, cpu request=200m, avg usage=280m (140% utilization): desiredReplicas = ceil(3 * (140 / 70)) = 6 replicas (within [2, 10])
    - PVC reports-data requests 20Gi ReadWriteOnce storage from StorageClass gp3-retain (provisioning and encryption depend on that StorageClass configuration)
  text: With those sample CPU inputs, the HPA formula recommends 6 replicas within the [2, 10] bounds, while the PVC requests 20 GiB from StorageClass gp3-retain; actual scaling depends on live target metrics, and volume provisioning and encryption depend on the named StorageClass provisioner. [src:k8s-hpa] [src:k8s-storage]
```

## Trace

```quarry-trace
caption: Compare three Kubernetes workload controllers and an autoscaler across identity, storage, and lifecycle rules. [src:k8s-storage] [src:k8s-hpa]
columns:
- Controller or autoscaler
- Pod identity & storage
- Best workload fit
rows:
- cells:
  - Deployment
  - Generated names, interchangeable identities; per-Pod ephemeral or mounted PVs
  - Stateless web APIs and workers
  text: Pods have generated names and interchangeable identities, and can use per-Pod ephemeral storage or mount persistent volumes as configured. [src:k8s-hpa]
- cells:
  - StatefulSet
  - Stable ordinal identities (pod-0, pod-1); own PVC per Pod when volumeClaimTemplates are configured
  - Databases, brokers, stateful caches
  text: Gives Pods stable ordinal hostnames and binds each Pod to its own PVC across reschedules when volumeClaimTemplates are configured. [src:luksa-k8s]
- cells:
  - Job / CronJob
  - Job runs to completion or failure; CronJob schedules Jobs
  - Migrations, reports, backups
  text: A Job runs until it completes or fails (with backoffLimit capping retries and activeDeadlineSeconds optionally bounding runtime), while a CronJob creates Jobs on a recurring schedule. [src:cncf-cka]
- cells:
  - HPA (autoscaling/v2)
  - Adjusts replica count of a scalable target
  - Elastic traffic matching CPU/RPS
  text: HPA can use resource, custom, or external metrics; resource utilization targets require declared requests for the relevant resource. [src:k8s-hpa]
```

## The trap

Creating an HPA for a Deployment whose containers omit resources.requests.cpu (or running without an available metrics-server) leaves the HPA stuck reporting <unknown>/70% and never scaling during a traffic spike. Always define realistic CPU requests and verify metrics-server before enabling resource-based autoscaling. [src:k8s-hpa]

## Quick checks

```quarry-quick
- id: cloud-and-devops/kubernetes-orchestration/storage-statefulsets-and-autoscaling/qc-hpa-math
  q: An HPA with minReplicas 2, maxReplicas 12, and no scale-up rate limit targets 50 percent average CPU utilization. Currently 4 Pods average 100 percent of their CPU request. What raw desired replica count does the HPA formula compute?
  a: "8 replicas: ceil(4 * (100 / 50)) = 8 (within the [2, 12] bounds)."
  why: The HPA formula multiplies current replicas by the ratio of observed metric to target metric and takes the ceiling before clamping to minReplicas/maxReplicas and applying any scaling policies.
  cite: k8s-hpa
- id: cloud-and-devops/kubernetes-orchestration/storage-statefulsets-and-autoscaling/qc-statefulset-vs-deploy
  q: Why does a replicated database cluster use a StatefulSet instead of a Deployment?
  a: A StatefulSet gives each replica a stable ordinal network identity (like db-0, db-1) and binds each replica to its own dedicated PersistentVolumeClaim.
  why: Deployments treat all replicas as interchangeable and share any referenced PVC across Pods.
  cite: luksa-k8s
- id: cloud-and-devops/kubernetes-orchestration/storage-statefulsets-and-autoscaling/qc-hpa-unknown
  q: Why might kubectl get hpa show <unknown>/70% and refuse to scale a healthy Deployment?
  a: The Deployment's containers are missing resources.requests.cpu (or metrics-server is unavailable in the cluster).
  why: Utilization percentage equals current CPU usage (from the cluster metrics API, typically metrics-server) divided by the container's declared CPU request.
  cite: k8s-hpa
```
