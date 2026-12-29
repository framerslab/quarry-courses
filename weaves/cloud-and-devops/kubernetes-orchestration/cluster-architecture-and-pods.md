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
    title: 'Kubernetes Documentation: Cluster Components and Pod Lifecycle'
    url: https://kubernetes.io/docs/concepts/overview/components/
    accessed: "2026-12-09"
  - id: cncf-cka
    publisher: Cloud Native Computing Foundation (CNCF)
    title: Certified Kubernetes Administrator (CKA) Curriculum
    url: https://www.cncf.io/training/certification/cka/
    accessed: "2026-12-09"
  - id: luksa-k8s
    publisher: Manning Publications
    title: 'Marko Luksa: Kubernetes in Action (2nd Edition)'
    url: https://www.manning.com/books/kubernetes-in-action-second-edition
    accessed: "2026-12-09"
  - id: helsinki-k8s
    publisher: University of Helsinki
    title: 'DevOps with Kubernetes: Core Workloads and Configuration'
    url: https://devopswithkubernetes.com/
    accessed: "2026-12-09"
---

# Control plane, nodes and Pods

## In plain words

A Kubernetes cluster splits into a control plane (API server, etcd, scheduler, and controller manager) that maintains desired state and worker nodes (kubelet, container runtime, and kube-proxy) that execute Pods, the atomic scheduling unit pairing containers with ConfigMaps, resource limits, and health probes. [src:k8s-components] [src:cncf-cka]

Like declarative IaC, Kubernetes accepts desired YAML manifests through the API server and continuously reconciles live cluster state toward them. The API server validates and persists every object into etcd, the scheduler binds unscheduled Pods through the API server to worker nodes that satisfy CPU, memory, and affinity constraints, and controllers watch for drift such as crashed Pods. Each worker node's kubelet watches the API server and asks the container runtime to start assigned Pods whose containers share a network namespace while enforcing cgroup requests and limits. [src:k8s-components] [src:luksa-k8s]

Pods receive non-sensitive configuration from ConfigMaps, sensitive data from Secrets, and three distinct health probes managed by kubelet: a startupProbe delays other checks for slow-booting apps, a readinessProbe decides whether the Pod should receive Service traffic, and a livenessProbe restarts a deadlocked container automatically. [src:k8s-components] [src:helsinki-k8s]

## Picture

```quarry-visual
caption: The API server persists changes to Kubernetes API objects in etcd, while kubelets watch the API server and reconcile assigned Pods on their nodes. [src:k8s-components]
alt: Left-to-right flowchart from kubectl to API Server, which persists objects in etcd State and coordinates with Scheduler and Node Kubelet, with Node Kubelet reconciling the Running Pod. [src:k8s-components]
text: Kubernetes components persist API object changes through the API server, which writes them to etcd (other authorized etcd clients can also write directly); the scheduler records Pod assignments through the API server and kubelets watch the API server for those assignments. [src:k8s-components]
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
  alt: Flowchart from kubectl to API Server, connecting to etcd State, with Scheduler and Node Kubelet communicating with API Server and Node Kubelet running the Pod. [src:k8s-components]
```

![Flowchart from kubectl to API Server, connecting to etcd State, with Scheduler and Node Kubelet communicating with API Server and Node Kubelet running the Pod.](./assets/diagrams/cluster-architecture-and-pods-picture-1.svg)

## Why it works

Debugging a Pending or CrashLoopBackOff Pod is guesswork unless you know which component owns each step: Pending points to scheduling constraints, insufficient node capacity, or container setup, ImagePullBackOff points to kubelet registry access, and failing readiness probes explain why a running Pod receives zero traffic. [src:cncf-cka] [src:luksa-k8s]

## The rule

Treat Pods as disposable units, declare explicit CPU/memory requests and memory limits, separate configuration into ConfigMaps, and configure readiness and liveness probes with distinct purposes. [src:k8s-components] [src:luksa-k8s]

## How to do it

1. Trace Pod lifecycle events with kubectl describe pod to separate scheduling failures (scheduler) from startup or probe failures (kubelet). [src:cncf-cka]
2. Inject non-secret configuration via ConfigMap environment variables or mounted files so environment-specific settings live outside the container image. [src:helsinki-k8s]
3. Set resources.requests for scheduler placement and resources.limits.memory to configure the container's cgroup memory ceiling. [src:k8s-components]
4. Add a lightweight readinessProbe (such as GET /readyz) to gate traffic and a separate livenessProbe (GET /livez) to restart frozen processes. [src:luksa-k8s]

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
    Illustrative control-plane sequence (declarative YAML only; actual scheduling and image pull depend on the cluster and registry): [src:k8s-components] [src:luksa-k8s]
    1. API server validates schema and persists Pod in etcd
    2. Scheduler checks requests (200m CPU, 128Mi memory) against allocatable node capacity and existing requests
    3. Kubelet pulls the pinned digest, injects catalog-config entries as environment variables via envFrom, and starts PID 1 as UID 10001
    4. /readyz gates Service endpoint readiness while /livez monitors process liveness
  text: The Pod runs non-root, pins a full 64-character SHA-256 digest, declares 200 millicores and 128 MiB as requests the scheduler uses for placement, sets a 256 MiB memory limit, injects ConfigMap keys via envFrom, and separates readiness from liveness probes. [src:k8s-components] [src:luksa-k8s]
```

## Trace

```quarry-trace
caption: Match common Pod statuses to the responsible Kubernetes component and first diagnostic check. [src:k8s-components] [src:cncf-cka]
columns:
- Pod status
- Component involved
- Likely root cause
rows:
- cells:
  - Pending
  - kube-scheduler or kubelet
  - Awaiting scheduling or container startup
  text: The Pod is awaiting scheduling or container startup. Check Pod events to distinguish unschedulable Pods from scheduled Pods still pulling images or setting up. [src:k8s-components]
- cells:
  - ImagePullBackOff
  - kubelet / runtime
  - Repeated image pull failures on scheduled node
  text: The Pod was already scheduled to a node and kubelet is backing off after failed image pulls; check Pod events for the specific pull error (such as an invalid digest or missing registry credentials). [src:cncf-cka]
- cells:
  - Running (0/1 Ready) [src:luksa-k8s]
  - kubelet readinessProbe
  - Container started but /readyz fails
  text: A failed readiness probe normally removes the Pod from Service traffic and leaves the container running. [src:luksa-k8s]
- cells:
  - OOMKilled (Exit 137) [src:k8s-components]
  - Linux kernel cgroup
  - Accounted memory exceeded limits.memory
  text: Linux terminated the process with SIGKILL (signal 9, reported as exit code 128 + 9 = 137) when its cgroup accounted memory (which can include more than RSS) breached limits.memory. [src:k8s-components]
```

## The trap

Pointing a livenessProbe at a shared external dependency like a database turns a brief database slow-down into a restart storm: kubelet kills and restarts affected containers across multiple Pods (subject to their restart policy) instead of removing unready Pods from traffic. Keep livenessProbe strictly local to the container process. [src:luksa-k8s]

## Quick checks

```quarry-quick
- id: cloud-and-devops/kubernetes-orchestration/cluster-architecture-and-pods/qc-readiness-vs-liveness
  q: What does kubelet do differently when a Pod fails its readinessProbe versus its livenessProbe?
  a: A failed readinessProbe removes the Pod from Service traffic, whereas a failed livenessProbe causes kubelet to terminate and restart the container subject to the Pod's restartPolicy.
  why: Readiness gates incoming requests while liveness recovers wedged or deadlocked processes.
  cite: luksa-k8s
- id: cloud-and-devops/kubernetes-orchestration/cluster-architecture-and-pods/qc-control-plane
  q: Which control-plane component handles Kubernetes API writes, which component stores the persisted API objects, and which component selects a worker node for an unscheduled Pod?
  a: kube-apiserver validates and handles API writes, etcd stores the persisted API objects, and kube-scheduler binds unscheduled Pods to worker nodes.
  why: Kubernetes control-plane components read and write cluster API objects through kube-apiserver, which persists them in etcd while kube-scheduler records node assignments.
  cite: k8s-components
- id: cloud-and-devops/kubernetes-orchestration/cluster-architecture-and-pods/qc-pending-pod
  q: A newly created Pod stays in Pending state. Why is Pending status alone insufficient to identify the cause, and what resource-request condition can prevent scheduling?
  a: Pending covers both awaiting scheduling and container startup, so Pod events are needed; one scheduling cause is spec.containers[].resources.requests exceeding the remaining allocatable CPU or memory on every eligible node.
  why: Checking Pod events distinguishes unschedulable Pods (such as unsatisfied requests or taints) from scheduled Pods still pulling images or setting up.
  cite: cncf-cka
```
