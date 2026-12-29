---
id: b8e7f2a6-791e-5c44-ade3-e17c8cc0c85d
slug: overview
title: Kubernetes orchestration
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/kubernetes-orchestration
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - cluster-architecture-and-pods
  - deployments-replicasets-and-services
  - storage-statefulsets-and-autoscaling
  - rbac-network-policies-and-helm
---

# Kubernetes orchestration

## The story

Orchestrate containerized workloads across a fleet of nodes using Kubernetes control-plane reconciliation, Deployments, Services, Ingress and Gateway routing, persistent storage, StatefulSets, autoscaling, RBAC, NetworkPolicies, and Helm.

## Vocabulary

```quarry-vocab
- id: cloud-and-devops/kubernetes-orchestration/term/pod
  term: Pod
  plain: 'The smallest deployable compute unit in Kubernetes: one or more tightly coupled containers sharing a single IP address, network namespace, and mounted volumes.'
- id: cloud-and-devops/kubernetes-orchestration/term/reconciliation-loop
  term: Reconciliation loop
  plain: A continuous control-plane loop that observes actual cluster state, compares it with declared YAML spec stored in etcd, and acts to close any gap.
- id: cloud-and-devops/kubernetes-orchestration/term/service
  term: Kubernetes Service
  plain: A stable virtual IP and internal DNS name that load-balances traffic across a dynamic set of ready Pods matched by label selectors.
- id: cloud-and-devops/kubernetes-orchestration/term/pvc
  term: PersistentVolumeClaim
  plain: A workload's declarative request for durable storage size and access mode, bound automatically by the cluster to a PersistentVolume backed by cloud disk.
- id: cloud-and-devops/kubernetes-orchestration/term/hpa
  term: HorizontalPodAutoscaler
  plain: A Kubernetes controller that adjusts a Deployment or StatefulSet replica count automatically based on observed CPU, memory, or custom metrics.
- id: cloud-and-devops/kubernetes-orchestration/term/rbac
  term: Role-Based Access Control (RBAC)
  plain: Kubernetes authorization mapping identities (users or ServiceAccounts) through RoleBindings to Roles that permit specific API verbs on named resources.
```
