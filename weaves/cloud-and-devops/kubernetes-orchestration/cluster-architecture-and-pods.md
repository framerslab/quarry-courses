---
id: "6d51fe66-af46-5674-b8aa-8227759c9444"
slug: cluster-architecture-and-pods
title: Control plane, nodes and Pods
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/kubernetes-orchestration/cluster-architecture-and-pods
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: k8s-components
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Kubernetes Components'
    url: https://kubernetes.io/docs/concepts/overview/components/
    accessed: "2026-12-23"
    license: CC BY 4.0
  - id: k8s-objects
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Objects In Kubernetes'
    url: https://kubernetes.io/docs/concepts/overview/working-with-objects/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-pods
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Pods'
    url: https://kubernetes.io/docs/concepts/workloads/pods/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-configmap
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: ConfigMaps'
    url: https://kubernetes.io/docs/concepts/configuration/configmap/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-apiserver
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: kube-apiserver'
    url: https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-scheduler
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Kubernetes Scheduler'
    url: https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-resources
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Resource Management for Pods and Containers'
    url: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-kubelet-loop
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Kubelet Sync Loop'
    url: https://kubernetes.io/docs/reference/node/kubelet-sync-loop/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-watch-kep
    publisher: Kubernetes Authors
    title: 'Kubernetes Enhancement Proposal 956: Watch bookmark'
    url: https://github.com/kubernetes/enhancements/blob/master/keps/sig-api-machinery/956-watch-bookmark/README.md
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: k8s-pod-lifecycle
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Pod Lifecycle'
    url: https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
    accessed: "2026-12-23"
    license: CC BY 4.0
  - id: k8s-probes
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Liveness, Readiness, and Startup Probes'
    url: https://kubernetes.io/docs/concepts/workloads/pods/probes/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-etcd
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Operating etcd clusters for Kubernetes'
    url: https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/#securing-etcd-clusters
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Securing etcd clusters
  - id: k8s-debug-pods
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Debug Pods'
    url: https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-images
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Images'
    url: https://kubernetes.io/docs/concepts/containers/images/#imagepullbackoff
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: ImagePullBackOff
  - id: docker-metrics
    publisher: Docker
    title: 'Docker Docs: Runtime metrics'
    url: https://docs.docker.com/engine/containers/runmetrics/#memory-metrics-memorystat
    accessed: "2026-12-24"
    license: All rights reserved
    section: 'Memory metrics: memory.stat'
  - id: docker-ps
    publisher: Docker
    title: 'Docker Docs: docker container ls'
    url: https://docs.docker.com/reference/cli/docker/container/ls/
    accessed: "2026-12-24"
    license: All rights reserved
    section: Filter by exit signal
  - id: eks-availability
    publisher: Amazon Web Services
    title: 'Amazon EKS Best Practices Guide: Running highly-available applications'
    url: https://docs.aws.amazon.com/eks/latest/best-practices/application.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
---

# Control plane, nodes and Pods

## In plain words

A Kubernetes cluster splits into a control plane (API server, etcd, scheduler, and controller manager) that maintains desired state [src:k8s-components] [src:k8s-objects] and worker nodes (kubelet, container runtime, and kube-proxy) that execute Pods, the atomic scheduling unit pairing containers with ConfigMaps, resource limits, and health probes. [src:k8s-components] [src:k8s-pods] [src:k8s-configmap]

Like declarative IaC, Kubernetes accepts desired YAML manifests through the API server and continuously reconciles live cluster state toward them. [src:k8s-objects] The API server validates objects such as Deployments and Pods and persists them in etcd [src:k8s-apiserver] [src:k8s-components], the scheduler binds unscheduled Pods through the API server to worker nodes that satisfy CPU, memory, and affinity constraints [src:k8s-scheduler] [src:k8s-resources], and controllers watch for drift such as crashed Pods. [src:k8s-pods] Each worker node's kubelet watches the API server and asks the container runtime to start assigned Pods whose containers share a network namespace. Resource limits are applied through cgroups, while a memory request mainly guides scheduling. [src:k8s-watch-kep] [src:k8s-pods] [src:k8s-resources]

Pods receive non-sensitive configuration from ConfigMaps, sensitive data from Secrets [src:k8s-configmap], and three distinct health probes managed by kubelet: a startupProbe delays other checks for slow-booting apps, a readinessProbe decides whether the Pod should receive Service traffic, and a livenessProbe restarts a deadlocked container automatically. [src:k8s-probes]

## Picture

```quarry-visual
caption: The API server persists changes to Kubernetes API objects in etcd, while kubelets watch the API server and reconcile assigned Pods on their nodes. [src:k8s-components] [src:k8s-watch-kep] [src:k8s-kubelet-loop]
alt: Left-to-right flowchart from kubectl to API Server, which persists objects in etcd State and coordinates with Scheduler and Node Kubelet, with Node Kubelet reconciling the Running Pod.
text: Kubernetes components persist API object changes through the API server, which writes them to etcd (other authorized etcd clients can also write directly) [src:k8s-apiserver] [src:k8s-components] [src:k8s-etcd]; the scheduler records Pod assignments through the API server and kubelets watch the API server for those assignments. [src:k8s-scheduler] [src:k8s-watch-kep] [src:k8s-kubelet-loop]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        CLI[kubectl] --> API[API Server]
        API --> Etcd[(etcd State)]
        Sch[Scheduler] <--> API
        Kub[Node Kubelet] <--> API
        Kub --> Pod[Running Pod]
    title: Kubernetes control and node flow
  alt: Flowchart from kubectl to API Server, connecting to etcd State, with Scheduler and Node Kubelet communicating with API Server and Node Kubelet running the Pod.
```

![Flowchart from kubectl to API Server, connecting to etcd State, with Scheduler and Node Kubelet communicating with API Server and Node Kubelet running the Pod.](./assets/diagrams/cluster-architecture-and-pods-picture-1.svg)

## Why it works

Debugging a Pending or CrashLoopBackOff Pod is guesswork unless you know which component owns each step: Pending points to scheduling constraints, insufficient node capacity, or container setup [src:k8s-pod-lifecycle] [src:k8s-debug-pods], ImagePullBackOff points to kubelet registry access [src:k8s-images], and failing readiness probes can explain why a running Pod receives no new Service traffic. [src:k8s-probes]

## The rule

Treat Pods as disposable units, declare explicit CPU/memory requests and memory limits, separate configuration into ConfigMaps, and configure readiness and liveness probes with distinct purposes. [src:k8s-pods] [src:k8s-configmap] [src:k8s-probes]

## How to do it

1. Trace Pod lifecycle events with kubectl describe pod to separate scheduling failures (scheduler) from startup or probe failures (kubelet). [src:k8s-debug-pods] [src:k8s-pod-lifecycle]
2. Inject non-secret configuration via ConfigMap environment variables or mounted files so environment-specific settings live outside the container image. [src:k8s-configmap]
3. Set resources.requests for scheduler placement and resources.limits.memory to configure the container's cgroup memory ceiling. [src:k8s-resources]
4. Add a lightweight readinessProbe (such as GET /readyz) to gate traffic and a separate livenessProbe (GET /livez) to restart frozen processes. [src:k8s-probes]

## Worked example

```quarry-example
- id: cloud-and-devops/kubernetes-orchestration/cluster-architecture-and-pods/pod-with-probes-config
  title: Pod template with non-root user, ConfigMap, resource limits, and probes
  code: |-
    apiVersion: v1
    kind: Pod
    metadata:
      name: catalog-api
      labels: { app: catalog }
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
      containers:
        - name: api
          image: registry.example/catalog@sha256:9c4a8b7d6e5f4a3b2c1d0e9f8a7b6c5d4e3f2a1b0c9d8e7f6a5b4c3d2e1f2f10
          ports: [{ containerPort: 8080 }]
          envFrom:
            - configMapRef: { name: catalog-config }
          resources:
            requests: { cpu: "200m", memory: "128Mi" }
            limits:   { memory: "256Mi" }
          readinessProbe:
            httpGet: { path: /readyz, port: 8080 }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /livez, port: 8080 }
            periodSeconds: 15
  stdin: ""
  output: |-
    Illustrative control-plane sequence (declarative YAML only; actual scheduling and image pull depend on the cluster and registry):
    1. API server validates schema and persists Pod in etcd
    2. Scheduler checks requests (200m CPU, 128Mi memory) against allocatable node capacity and existing requests
    3. Kubelet pulls the pinned digest, injects catalog-config entries as environment variables via envFrom, and starts PID 1 as UID 10001
    4. /readyz gates Service endpoint readiness while /livez monitors process liveness
  text: The manifest expects a ConfigMap named catalog-config in the Pod's namespace, and the container does not start without it. [src:k8s-configmap] The Pod runs non-root, pins a full 64-character SHA-256 digest, declares 200 millicores and 128 MiB as requests the scheduler uses for placement, sets a 256 MiB memory limit, injects ConfigMap keys via envFrom, and separates readiness from liveness probes.
```

## Trace

```quarry-trace
caption: Match common Pod statuses to the responsible Kubernetes component and first diagnostic check.
columns:
- Pod status
- Component involved
- Likely root cause
rows:
- cells:
  - Pending
  - kube-scheduler or kubelet
  - Awaiting scheduling or container startup
  text: Check Pod events to distinguish unschedulable Pods from scheduled Pods still pulling images or setting up. [src:k8s-pod-lifecycle] [src:k8s-debug-pods]
- cells:
  - ImagePullBackOff
  - kubelet / runtime
  - Repeated image pull failures on scheduled node
  text: The Pod was already scheduled to a node and kubelet is backing off after failed image pulls; check Pod events for the specific pull error (such as an invalid image name or missing registry credentials). [src:k8s-images] [src:k8s-debug-pods]
- cells:
  - Running (0/1 Ready) [src:k8s-probes]
  - kubelet readinessProbe
  - Container started but /readyz fails
  text: A failed readiness probe normally removes the Pod from Service traffic and leaves the container running. [src:k8s-probes]
- cells:
  - OOMKilled (Exit 137) [src:k8s-resources]
  - Linux kernel cgroup
  - Often the container's memory went over limits.memory
  text: Linux ended the process with SIGKILL (signal 9, exit code 137). [src:k8s-resources] [src:docker-ps] The limit counts all memory charged to the cgroup, which can be more than RSS. [src:docker-metrics] A node that runs out of memory can also kill a container that is below its limit. [src:k8s-resources]
```

## The trap

Pointing a livenessProbe at a shared external dependency like a database can turn a database slowdown into a restart storm. Once enough probes fail in a row, kubelet kills and restarts affected containers across multiple Pods (subject to their restart policy) instead of removing unready Pods from traffic. Keep livenessProbe strictly local to the container process. [src:k8s-probes] [src:eks-availability]

## Quick checks

```quarry-quick
- id: cloud-and-devops/kubernetes-orchestration/cluster-architecture-and-pods/qc-readiness-vs-liveness
  q: What does kubelet do differently when a Pod fails its readinessProbe versus its livenessProbe?
  a: A failed readinessProbe takes the Pod out of the Service's routing for new connections, whereas a failed livenessProbe causes kubelet to terminate and restart the container subject to the Pod's restartPolicy.
  why: A restart can clear a process that is stuck, while a Pod that is only busy or warming up needs time, not a restart.
  cite: k8s-probes
- id: cloud-and-devops/kubernetes-orchestration/cluster-architecture-and-pods/qc-control-plane
  q: Which control-plane component handles Kubernetes API writes, which component stores the persisted API objects, and which component selects a worker node for an unscheduled Pod?
  a: kube-apiserver validates and handles API writes, etcd stores the persisted API objects, and kube-scheduler binds unscheduled Pods to worker nodes.
  why: Because writes pass through the API server, each request is authenticated and validated before anything is stored.
  cite: k8s-components
- id: cloud-and-devops/kubernetes-orchestration/cluster-architecture-and-pods/qc-pending-pod
  q: A newly created Pod stays in Pending state. Why is Pending status alone insufficient to identify the cause, and what resource-request condition can prevent scheduling?
  a: Pending covers both awaiting scheduling and container startup, so Pod events are needed; one scheduling cause is spec.containers[].resources.requests exceeding the remaining allocatable CPU or memory on every eligible node.
  why: The events carry messages from the scheduler and the kubelet, so they can name an unmet request, a taint, or a failed image pull.
  cite: k8s-debug-pods
```
