---
id: "96f4b16e-07b9-5d74-8b8b-69256c98058c"
slug: deployments-replicasets-and-services
title: Deployments, Services and Ingress
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/kubernetes-orchestration/deployments-replicasets-and-services
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: k8s-deployments
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Deployments and ReplicaSets'
    url: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
    accessed: "2026-12-09"
  - id: k8s-services
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Services, Ingress, and Gateway API'
    url: https://kubernetes.io/docs/concepts/services-networking/service/
    accessed: "2026-12-09"
---

# Deployments, Services and Ingress

## In plain words

Never manage bare Pods in production: a Deployment owns ReplicaSets to reconcile your desired replica count and perform controlled rolling updates and rollbacks, while Services give ephemeral Pods a stable virtual IP and DNS name and Ingress or Gateway API exposes HTTP routes externally. [src:k8s-deployments] [src:k8s-services]

Because individual Pods are ephemeral and receive new IP addresses when rescheduled, a Service selects ready Pods in the same namespace whose labels match every key-value pair in the Service's spec.selector (Pods may carry additional labels) behind one stable virtual IP. A ClusterIP Service provides an internal cluster endpoint via CoreDNS (such as orders.prod.svc.cluster.local), NodePort allocates a port from the default 30000-32767 range on eligible node IPs, and LoadBalancer provisions a cloud load balancer targeting those Pods. [src:k8s-services]

When you update a Deployment's container digest, Kubernetes creates a new ReplicaSet, scales it up while scaling the old ReplicaSet down according to maxSurge (bounding desired replicas during rollout, though terminating Pods can temporarily push the total Pod count higher) and maxUnavailable (bounding unavailable replicas during scale-down), and retains the old ReplicaSet revision for kubectl rollout undo. Ingress and Gateway API routes terminate TLS and inspect HTTP paths at the cluster edge before forwarding requests to internal Services. [src:k8s-deployments] [src:k8s-services]

## Picture

```quarry-visual
caption: External HTTPS enters through Ingress or Gateway, routes to a stable Service, and lands on ready Pods owned by a Deployment's ReplicaSet. [src:k8s-services] [src:k8s-deployments]
alt: Left-to-right flowchart from Gateway/Ingress to Service ClusterIP, routing to Ready Pods managed by a ReplicaSet which is managed by a Deployment. [src:k8s-services] [src:k8s-deployments]
text: Service selectors match Pods by label independently of Pod IP changes while the Deployment manages the ReplicaSet that manages the Pods; readiness normally determines whether matching endpoints are eligible for Service traffic (an unready endpoint can still appear in an EndpointSlice), and graceful termination handles in-flight requests during Pod shutdown. [src:k8s-services] [src:k8s-deployments]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        GW[Gateway / Ingress] --> Svc[Service: ClusterIP]
        Svc --> P1[Pod v2 Ready]
        Svc --> P2[Pod v2 Ready]
        Dep[Deployment] -.->|Manages| RS[ReplicaSet]
        RS -.->|Manages| P1
        RS -.->|Manages| P2
    title: Ingress, Service, and Deployment
  alt: Flowchart from Gateway / Ingress to Service ClusterIP, sending traffic to Pod v2 Ready replicas while Deployment manages ReplicaSet and ReplicaSet manages both Pods. [src:k8s-services] [src:k8s-deployments]
```

![Flowchart from Gateway / Ingress to Service ClusterIP, sending traffic to Pod v2 Ready replicas while Deployment manages ReplicaSet and ReplicaSet manages both Pods.](./assets/diagrams/deployments-replicasets-and-services-picture-1.svg)

## Why it works

Bare Pods are not recreated if their worker node reboots or crashes, and hard-coding Pod IPs breaks when Pods are rescheduled. Combining Deployments, ClusterIP Services, and Gateway API or Ingress reconciles replica counts, decouples clients from Pod IPs, and consolidates HTTP edge routing. [src:k8s-deployments] [src:k8s-services]

## The rule

Run stateless workloads via Deployments with RollingUpdate bounds and PodDisruptionBudgets, route internal traffic through ClusterIP Services matched by selectors, and expose HTTP/HTTPS via Ingress or Gateway API. [src:k8s-deployments] [src:k8s-services]

## How to do it

1. Wrap your Pod template inside a Deployment with at least 2 replicas, a readinessProbe, and rollingUpdate maxUnavailable: 0 and maxSurge: 1 so rollout scale-down waits for replacement replicas to become available. [src:k8s-deployments]
2. Create a ClusterIP Service whose selector matches the Deployment's Pod labels and whose targetPort matches containerPort. [src:k8s-services]
3. Configure an Ingress or Gateway API HTTPRoute to bind your domain, TLS secret, and path prefixes to the internal ClusterIP Service. [src:k8s-services]
4. Verify rollout health with kubectl rollout status and practice kubectl rollout undo before shipping production traffic. [src:k8s-deployments]

## Worked example

```quarry-example
- id: cloud-and-devops/kubernetes-orchestration/deployments-replicasets-and-services/deployment-and-service
  title: Rolling-update Deployment with readinessProbe paired with ClusterIP Service
  code: |-
    apiVersion: apps/v1
    kind: Deployment
    metadata: { name: orders-api }
    spec:
      replicas: 3
      strategy:
        type: RollingUpdate
        rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
      selector:
        matchLabels: { app: orders-api }
      template:
        metadata:
          labels: { app: orders-api }
        spec:
          containers:
            - name: api
              image: registry.example/orders@sha256:4a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f88c2
              ports: [{ containerPort: 8080 }]
              readinessProbe:
                httpGet: { path: /readyz, port: 8080 }
                periodSeconds: 5
    ---
    apiVersion: v1
    kind: Service
    metadata: { name: orders-api }
    spec:
      type: ClusterIP
      selector: { app: orders-api }
      ports: [{ port: 80, targetPort: 8080 }]
  stdin: ""
  output: |-
    Hand-written rolling-update summary (this declarative YAML emits no runtime output): [src:k8s-deployments] [src:k8s-services]
    - With replicas=3, maxSurge=1, maxUnavailable=0, the Deployment can surge to 4 desired replicas and uses Pod readiness (plus any minReadySeconds) when determining availability for rollout scale-down
    - The ClusterIP Service orders-api selects matching Ready Pods in its namespace on port 80 -> targetPort 8080
    - Independent node failures can still reduce availability below 3; a separate PodDisruptionBudget constrains voluntary evictions through the Eviction API only
  text: The Deployment can surge to four desired replicas and uses readiness when determining availability for rollout scale-down, while the ClusterIP Service selects matching Pods in its namespace. A separate PodDisruptionBudget constrains voluntary evictions through the Eviction API, whereas independent node failures can still reduce availability. [src:k8s-deployments] [src:k8s-services]
```

## Trace

```quarry-trace
caption: Compare Kubernetes Service types and edge routing objects by exposure scope. [src:k8s-services]
columns:
- Networking object
- Reachable from
- Primary use case
rows:
- cells:
  - ClusterIP Service
  - Internal cluster endpoint by default
  - Default internal microservice DNS
  text: Provides an internal endpoint by default, though a separately configured Ingress, Gateway, or proxy can expose the backend API publicly. [src:k8s-services]
- cells:
  - NodePort Service
  - One node port per Service port (default 30000-32767) on eligible node IPs [src:k8s-services]
  - Low-level cluster testing / LB backend
  text: Kubernetes allocates one node port per Service port from the default inclusive range 30000-32767 and exposes it on eligible node IPs; configuration can restrict which node addresses serve the port. [src:k8s-services]
- cells:
  - LoadBalancer Service
  - External or private cloud LB address
  - Requests a cloud load balancer for a Service [src:k8s-services]
  text: Requests a load balancer from the implementation, which determines whether it has a public or private address and whether it can be shared. [src:k8s-services]
- cells:
  - Ingress / Gateway API
  - Shared HTTPS edge
  - Host/path routing + TLS for many Services
  text: Gateway API adds role-oriented, weighted canary routing. [src:k8s-services]
```

## The trap

Creating a separate type: LoadBalancer Service for every HTTP microservice provisions a separate cloud load balancer and public IP for each service. Keep HTTP Services as ClusterIP and route domains and paths through one shared Ingress or Gateway API controller. [src:k8s-services]

## Quick checks

```quarry-quick
- id: cloud-and-devops/kubernetes-orchestration/deployments-replicasets-and-services/qc-service-selector
  q: A Service returns no endpoints (kubectl get endpoints shows <none>) even though three Deployment Pods are Running and Ready. What is the first thing to check?
  a: Check that each key-value pair in the Service's spec.selector matches a label on the actual Pods in the same namespace (the Pods may have additional labels).
  why: Services populate their Endpoints/EndpointSlices strictly by matching every selector key-value pair against Pod labels in the same namespace.
  cite: k8s-services
- id: cloud-and-devops/kubernetes-orchestration/deployments-replicasets-and-services/qc-max-unavailable
  q: 'What does setting maxSurge: 1 and maxUnavailable: 0 on a 3-replica Deployment enforce during a rollout?'
  a: The controller can scale to four desired replicas during the rollout and scales down the old ReplicaSet only when it can preserve at least three available replicas (accounting for readiness and minReadySeconds), though independent failures can reduce availability below three and terminating Pods can temporarily push total Pod count above four.
  why: 'Setting maxUnavailable: 0 constrains the Deployment controller from scaling down old replicas before replacement replicas become available.'
  cite: k8s-deployments
- id: cloud-and-devops/kubernetes-orchestration/deployments-replicasets-and-services/qc-gateway-vs-lb
  q: Why do teams expose ten HTTP microservices through one Gateway API or Ingress controller instead of ten LoadBalancer Services?
  a: One shared edge controller handles host/path routing and TLS termination across all ten ClusterIP Services instead of provisioning ten separate LoadBalancer Services.
  why: Gateway API and Ingress consolidate L7 HTTP routing behind a single edge entry point.
  cite: k8s-services
```
