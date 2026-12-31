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
    title: 'Kubernetes Documentation: Persistent Volumes'
    url: https://kubernetes.io/docs/concepts/storage/persistent-volumes/
    accessed: "2026-12-23"
    license: CC BY 4.0
  - id: k8s-storageclass
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Storage Classes'
    url: https://kubernetes.io/docs/concepts/storage/storage-classes/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-statefulset
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: StatefulSets'
    url: https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-workloads
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Workload Management'
    url: https://kubernetes.io/docs/concepts/workloads/controllers/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-job
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Jobs'
    url: https://kubernetes.io/docs/concepts/workloads/controllers/job/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-cronjob
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: CronJob'
    url: https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-good-practices
    publisher: Kubernetes Authors
    title: 'Kubernetes Blog: Kubernetes Configuration Good Practices'
    url: https://kubernetes.io/blog/2025/11/25/configuration-good-practices/#managing-workloads-pods-deployments-and-jobs
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: 'Managing Workloads: Pods, Deployments, and Jobs'
  - id: k8s-hpa
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Horizontal Pod Autoscaling'
    url: https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: gke-hpa
    publisher: Google Cloud
    title: 'Google Kubernetes Engine: Troubleshoot horizontal Pod autoscaling'
    url: https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/horizontal-pod-autoscaling
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: docker-volumes
    publisher: Docker
    title: 'Docker Docs: Volumes'
    url: https://docs.docker.com/engine/storage/volumes/
    accessed: "2026-12-23"
    license: All rights reserved
  - id: k8s-single-instance
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Run a Single-Instance Stateful Application'
    url: https://kubernetes.io/docs/tasks/run-application/run-single-instance-stateful-application/#updating
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Updating
  - id: k8s-deployments
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Deployments'
    url: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
    accessed: "2026-12-23"
    license: CC BY 4.0
  - id: k8s-volumes
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Volumes'
    url: https://kubernetes.io/docs/concepts/storage/volumes/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-resources
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Resource Management for Pods and Containers'
    url: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
    accessed: "2026-12-24"
    license: CC BY 4.0
---

# Storage, StatefulSets and HPA

## In plain words

Kubernetes supports durable and batch workloads alongside stateless APIs through PersistentVolumeClaims backed by StorageClasses [src:k8s-storage], StatefulSets for stable network identity and, when configured, per-replica disks [src:k8s-statefulset], Jobs and CronJobs for run-to-completion tasks [src:k8s-workloads], and HorizontalPodAutoscalers (HPA) that adjust replica counts against CPU or custom metrics. [src:k8s-hpa]

As Docker named volumes decouple database files from disposable containers, PersistentVolumeClaims bind durable cloud disks across Pod restarts. [src:docker-volumes] [src:k8s-storage] A StorageClass provisions cloud block volumes dynamically on demand [src:k8s-storageclass], and setting reclaimPolicy: Retain leaves the underlying PersistentVolume in Released state for manual recovery or cleanup when a claim is deleted rather than deleting it automatically. [src:k8s-storageclass] [src:k8s-storage] While Deployments scale interchangeable stateless Pods, StatefulSets give each replica a sticky ordinal name and, when volumeClaimTemplates are set, its own PersistentVolumeClaim. [src:k8s-workloads] [src:k8s-statefulset]

For finite tasks such as database backups or nightly reports, Jobs and CronJobs run Pods to completion (with backoffLimit capping retries after failures and activeDeadlineSeconds available to bound runtime). [src:k8s-job] [src:k8s-cronjob] For elastic web traffic, an HPA reads Pod resource metrics from the cluster metrics API (typically served by metrics-server) and computes desiredReplicas = ceil(currentReplicas * (currentMetric / targetMetric)) using the Pod's declared CPU requests as the denominator, adjusting replicas within minReplicas and maxReplicas bounds subject to scaling tolerance and stabilization policies; [src:k8s-hpa] [src:gke-hpa] if a running Pod lacks a CPU request for any of its containers and has none for the whole Pod, or the resource metrics API is unavailable, the HPA reports unknown utilization and cannot compute a CPU-based scaling target. [src:k8s-hpa] [src:gke-hpa] When a manifest leaves the request out, a CPU limit or a namespace default can fill it in. [src:k8s-resources]

## Picture

```quarry-visual
caption: In this illustrative chart, the HPA may add replicas when observed CPU utilization exceeds the 70 percent target by enough to meet its scaling tolerance, subject to replica bounds and scaling policies. [src:k8s-hpa] [src:gke-hpa]
alt: Illustrative line chart of sample average Pod CPU utilization across minutes 0 to 25, peaking at 92 percent at minute 15 and falling to 52 percent at minute 25, with a solid horizontal rule at the 70 percent target.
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
  alt: Illustrative line chart showing sample average Pod CPU utilization peaking at 92 percent at minute 15 and falling to 52 percent at minute 25, with a solid horizontal rule at the 70 percent target.
```

![Illustrative line chart showing sample average Pod CPU utilization peaking at 92 percent at minute 15 and falling to 52 percent at minute 25, with a solid horizontal rule at the 70 percent target.](./assets/diagrams/storage-statefulsets-and-autoscaling-picture-1.svg)

## Why it works

Running a database inside a regular Deployment can make two replicas fight over one disk or lose identity on restart [src:k8s-single-instance] [src:k8s-statefulset], while running a HorizontalPodAutoscaler on Pods that carry no CPU request breaks CPU-based scaling because the HPA cannot compute utilization percentages without a request baseline. [src:k8s-hpa] [src:gke-hpa]

## The rule

Use StatefulSets with volumeClaimTemplates for stateful clustered services, Jobs or CronJobs for finite tasks, and HPAs paired with accurate CPU requests and sane min/max replica limits. [src:k8s-statefulset] [src:k8s-workloads] [src:gke-hpa]

## How to do it

1. For irreplaceable data, choose or create a StorageClass with reclaimPolicy: Retain first, then request the storage through a PersistentVolumeClaim that names that StorageClass. [src:k8s-storage] [src:k8s-storageclass]
2. Choose a StatefulSet (paired with a headless Service, whose spec sets clusterIP: None) when replicas need stable hostnames like db-0 and db-1 plus isolated volumes. [src:k8s-statefulset]
3. Use a Job (with backoffLimit) for schema migrations and batch exports, and a CronJob (with concurrencyPolicy: Forbid as well) for scheduled cleanups. [src:k8s-job] [src:k8s-cronjob] [src:k8s-good-practices]
4. Declare resources.requests.cpu on every container before attaching an HPA, and set maxReplicas to bound the maximum replica count the HPA can request. [src:gke-hpa]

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
    Illustrative HPA calculation and PVC request summary (actual scaling and volume provisioning depend on live cluster metrics and the gp3-retain StorageClass provisioner):
    - Given currentReplicas=3, cpu request=200m, avg usage=280m (140% utilization): desiredReplicas = ceil(3 * (140 / 70)) = 6 replicas (within [2, 10])
    - PVC reports-data requests 20Gi ReadWriteOnce storage from StorageClass gp3-retain (provisioning and encryption depend on that StorageClass configuration)
  text: 'The container in the orders-api Deployment must first declare resources.requests.cpu: 200m, which the manifest of the lesson before leaves out. With those sample CPU inputs, the HPA formula recommends 6 replicas within the [2, 10] bounds, while the PVC requests 20 GiB from StorageClass gp3-retain, which has to exist first. Actual scaling depends on live metrics, and provisioning and encryption depend on that StorageClass. [src:k8s-hpa] [src:k8s-storageclass]'
```

## Trace

```quarry-trace
caption: Compare Kubernetes workload controllers and an autoscaler across identity, storage, and lifecycle rules.
columns:
- Controller or autoscaler
- Pod identity & storage
- Best workload fit
rows:
- cells:
  - Deployment
  - Generated names, interchangeable identities; per-Pod ephemeral or mounted PVs
  - Stateless web APIs and workers
  text: A PVC named in the Pod template is shared by every replica, so replicas that each need a lasting disk of their own fit a StatefulSet better. [src:k8s-deployments] [src:k8s-workloads] [src:k8s-volumes]
- cells:
  - StatefulSet
  - Stable ordinal identities (pod-0, pod-1); own PVC per Pod when volumeClaimTemplates are configured
  - Databases, brokers, stateful caches
  text: With volumeClaimTemplates, the replacement for pod-0 takes the same name and mounts the same claim, so it finds its data again. [src:k8s-statefulset]
- cells:
  - Job / CronJob
  - Generated Pod names; ephemeral storage or mounted PVs
  - Migrations, reports, backups
  text: A Job runs until it completes or fails (with backoffLimit capping retries and activeDeadlineSeconds optionally bounding runtime), while a CronJob creates Jobs on a recurring schedule. [src:k8s-job] [src:k8s-cronjob]
- cells:
  - HPA (autoscaling/v2)
  - No Pods of its own; adjusts replica count of a scalable target
  - Elastic traffic matching CPU/RPS
  text: HPA can use resource, custom, or external metrics; resource utilization targets require declared requests for the relevant resource. [src:k8s-hpa]
```

## The trap

Creating an HPA for a Deployment whose Pods carry no CPU request, or in a cluster without a working resource metrics API, leaves the HPA reporting <unknown>/70% and not scaling on CPU during a traffic spike. Always define realistic CPU requests and check the metrics API (often served by metrics-server) before enabling resource-based autoscaling. [src:gke-hpa] [src:k8s-hpa]

## Quick checks

```quarry-quick
- id: cloud-and-devops/kubernetes-orchestration/storage-statefulsets-and-autoscaling/qc-hpa-math
  q: An HPA with minReplicas 2, maxReplicas 12, and no scale-up rate limit targets 50 percent average CPU utilization. Currently 4 Pods average 100 percent of their CPU request. What raw desired replica count does the HPA formula compute?
  a: "8 replicas: ceil(4 * (100 / 50)) = 8 (within the [2, 12] bounds)."
  why: The Pods use twice the target, so the formula asks for twice as many replicas.
  cite: k8s-hpa
- id: cloud-and-devops/kubernetes-orchestration/storage-statefulsets-and-autoscaling/qc-statefulset-vs-deploy
  q: Why does a replicated database cluster use a StatefulSet instead of a Deployment?
  a: A StatefulSet gives each replica a stable ordinal network identity (like db-0, db-1) and, when volumeClaimTemplates is set, binds each replica to its own dedicated PersistentVolumeClaim.
  why: Deployments treat all replicas as interchangeable, and a PVC named in the Pod template is shared by all of them.
  cite: k8s-statefulset
- id: cloud-and-devops/kubernetes-orchestration/storage-statefulsets-and-autoscaling/qc-hpa-unknown
  q: Why might kubectl get hpa show <unknown>/70% and refuse to scale a healthy Deployment?
  a: The running Pods carry no CPU request, or the cluster's resource metrics API is unavailable, for example because metrics-server is missing.
  why: Utilization is measured CPU usage divided by the CPU request, so the percentage needs both numbers.
  cite: k8s-hpa
```
