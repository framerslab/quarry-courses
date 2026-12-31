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
    title: 'Kubernetes Documentation: Deployments'
    url: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
    accessed: "2026-12-23"
    license: CC BY 4.0
  - id: k8s-services
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Service'
    url: https://kubernetes.io/docs/concepts/services-networking/service/
    accessed: "2026-12-23"
    license: CC BY 4.0
  - id: k8s-good-practices
    publisher: Kubernetes Authors
    title: 'Kubernetes Blog: Kubernetes Configuration Good Practices'
    url: https://kubernetes.io/blog/2025/11/25/configuration-good-practices/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-replicaset
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: ReplicaSet'
    url: https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-connect-services
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Connecting Applications with Services'
    url: https://kubernetes.io/docs/tutorials/services/connect-applications-service/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-ingress
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Ingress'
    url: https://kubernetes.io/docs/concepts/services-networking/ingress/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-gateway
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Gateway API'
    url: https://kubernetes.io/docs/concepts/services-networking/gateway/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: gateway-tls
    publisher: Kubernetes Authors
    title: 'Gateway API: TLS Configuration'
    url: https://gateway-api.sigs.k8s.io/guides/user-guides/tls/
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: gateway-splitting
    publisher: Kubernetes Authors
    title: 'Gateway API: HTTP traffic splitting'
    url: https://gateway-api.sigs.k8s.io/guides/user-guides/traffic-splitting/
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: k8s-endpointslices
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: EndpointSlices'
    url: https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-pod-termination
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Termination of Pods'
    url: https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-disruptions
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Disruptions'
    url: https://kubernetes.io/docs/concepts/workloads/pods/disruptions/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-labels
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Labels and Selectors'
    url: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: lattice-service
    publisher: Amazon Web Services
    title: 'Amazon VPC Lattice Gateway API Controller: Service API Reference'
    url: https://www.gateway-api-controller.eks.aws.dev/dev/api-types/service/
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: metallb-usage
    publisher: MetalLB
    title: 'MetalLB: Usage'
    url: https://metallb.io/usage/#ip-address-sharing
    accessed: "2026-12-24"
    license: Apache-2.0
    section: IP address sharing
---

# Deployments, Services and Ingress

## In plain words

Do not run a production service as bare Pods: a Deployment owns ReplicaSets to reconcile your desired replica count and perform controlled rolling updates and rollbacks, while Services give ephemeral Pods a stable virtual IP and DNS name and Ingress or Gateway API exposes HTTP routes externally. [src:k8s-good-practices] [src:k8s-connect-services] [src:k8s-services]

Because individual Pods are ephemeral and a replacement Pod usually gets a new IP address [src:k8s-services] [src:k8s-connect-services], a Service selects ready Pods in the same namespace whose labels match every key-value pair in the Service's spec.selector (Pods may carry additional labels) [src:k8s-services] [src:lattice-service] [src:k8s-labels] behind one stable virtual IP. [src:k8s-connect-services] A ClusterIP Service provides an internal cluster endpoint via CoreDNS (such as orders.prod.svc.cluster.local) [src:k8s-services] [src:k8s-good-practices], NodePort allocates a port from the default 30000-32767 range on eligible node IPs, and LoadBalancer asks the cluster's cloud provider, or another load balancer implementation that is installed, for an external load balancer. [src:k8s-services]

When you update a Deployment's container digest, Kubernetes creates a new ReplicaSet, scales it up while scaling the old ReplicaSet down according to maxSurge (bounding desired replicas during rollout, though terminating Pods can temporarily push the total Pod count higher) and maxUnavailable (bounding unavailable replicas during scale-down), and retains the old ReplicaSet revision for kubectl rollout undo. [src:k8s-deployments] An Ingress or a Gateway, served by a controller that must run in the cluster or come with your provider, can terminate TLS and match HTTP paths at the cluster edge before forwarding requests to internal Services. [src:k8s-ingress] [src:k8s-gateway] [src:gateway-tls]

## Picture

```quarry-visual
caption: External HTTPS enters through Ingress or Gateway, routes to a stable Service, and lands on ready Pods owned by a Deployment's ReplicaSet. [src:k8s-ingress] [src:k8s-services] [src:k8s-replicaset]
alt: Left-to-right flowchart from Gateway/Ingress to Service ClusterIP, routing to Ready Pods managed by a ReplicaSet which is managed by a Deployment.
text: Service selectors match Pods by label independently of Pod IP changes while the Deployment manages the ReplicaSet that manages the Pods [src:k8s-connect-services] [src:k8s-deployments]; readiness normally determines whether matching endpoints are eligible for Service traffic (an unready endpoint can still appear in an EndpointSlice) [src:k8s-endpointslices], and graceful termination gives an application that handles SIGTERM time to finish in-flight requests. [src:k8s-pod-termination]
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
  alt: Flowchart from Gateway / Ingress to Service ClusterIP, sending traffic to Pod v2 Ready replicas while Deployment manages ReplicaSet and ReplicaSet manages both Pods.
```

![Flowchart from Gateway / Ingress to Service ClusterIP, sending traffic to Pod v2 Ready replicas while Deployment manages ReplicaSet and ReplicaSet manages both Pods.](./assets/diagrams/deployments-replicasets-and-services-picture-1.svg)

## Why it works

Nothing recreates a bare Pod when its worker node fails, and hard-coded Pod IPs break when Pods are replaced. [src:k8s-good-practices] [src:k8s-replicaset] [src:k8s-connect-services] Combining Deployments, ClusterIP Services, and Gateway API or Ingress reconciles replica counts, decouples clients from Pod IPs, and consolidates HTTP edge routing. [src:k8s-good-practices] [src:k8s-connect-services] [src:k8s-services]

## The rule

Run stateless workloads via Deployments with RollingUpdate bounds and PodDisruptionBudgets, route internal traffic through ClusterIP Services matched by selectors, and expose HTTP/HTTPS via Ingress or Gateway API. [src:k8s-deployments] [src:k8s-disruptions] [src:k8s-services]

## How to do it

1. Wrap your Pod template inside a Deployment with at least 2 replicas, a readinessProbe, and rollingUpdate maxUnavailable: 0 and maxSurge: 1 so rollout scale-down waits for replacement replicas to become available. [src:k8s-deployments]
2. Create a ClusterIP Service whose selector matches the Deployment's Pod labels and whose targetPort matches containerPort. [src:k8s-connect-services]
3. With an Ingress controller or a Gateway API implementation in place, bind your domain, TLS Secret, and path prefixes to the internal ClusterIP Service. One Ingress object holds all three; with Gateway API, the Gateway's HTTPS listener holds the certificate and an attached HTTPRoute holds the paths. [src:k8s-ingress] [src:k8s-gateway] [src:gateway-tls]
4. Verify rollout health with kubectl rollout status deployment/orders-api. After a second release, practice kubectl rollout undo deployment/orders-api before shipping production traffic. [src:k8s-deployments]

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
    Hand-written rolling-update summary (this declarative YAML emits no runtime output):
    - With replicas=3, maxSurge=1, maxUnavailable=0, the Deployment can surge to 4 desired replicas and uses Pod readiness (plus any minReadySeconds) when determining availability for rollout scale-down
    - The ClusterIP Service orders-api selects matching Ready Pods in its namespace on port 80 -> targetPort 8080
    - Independent node failures can still reduce availability below 3; a separate PodDisruptionBudget constrains voluntary evictions through the Eviction API only
  text: 'With maxUnavailable: 0 the rollout needs the extra surge Pod, because no healthy old replica may stop before a new one is available. [src:k8s-deployments] A PodDisruptionBudget does not govern this rollout; it matters when someone drains a node. [src:k8s-disruptions]'
```

## Trace

```quarry-trace
caption: Compare a Deployment, three Service types, and the edge routing objects by where each can be reached.
columns:
- Networking object
- Reachable from
- Primary use case
rows:
- cells:
  - Deployment
  - No address of its own; its Pods can be exposed through a Service
  - Runs replicas and rolls out new versions
  text: For a Deployment that has no Service, kubectl expose creates one that selects its Pods. [src:k8s-connect-services]
- cells:
  - ClusterIP Service
  - Internal cluster endpoint by default [src:k8s-services]
  - Default internal microservice DNS
  text: An Ingress, Gateway, or proxy placed in front of it can make the backend public. [src:k8s-services] [src:k8s-gateway]
- cells:
  - NodePort Service
  - One node port per Service port (default 30000-32767) on eligible node IPs [src:k8s-services]
  - Low-level cluster testing / LB backend
  text: Cluster configuration can restrict which node addresses serve the port, so check them before you point a load balancer at a node. [src:k8s-services]
- cells:
  - LoadBalancer Service
  - External or private cloud LB address
  - Requests a cloud load balancer for a Service [src:k8s-services]
  text: Requests a load balancer from the implementation, which determines whether it has a public or private address and whether it can be shared. [src:k8s-services] [src:metallb-usage]
- cells:
  - Ingress / Gateway API
  - A public or private edge address, depending on configuration
  - Host/path routing, with optional TLS, for many Services
  text: Gateway API can also split traffic between versions by weight, which suits a canary release. [src:k8s-gateway] [src:gateway-splitting]
```

## The trap

Creating a separate type: LoadBalancer Service for every HTTP microservice can provision a separate cloud load balancer for each service, depending on the implementation. Keep HTTP Services as ClusterIP and route domains and paths through one shared edge: one Ingress, or one Gateway with many routes. [src:k8s-services] [src:k8s-connect-services] [src:k8s-ingress]

## Quick checks

```quarry-quick
- id: cloud-and-devops/kubernetes-orchestration/deployments-replicasets-and-services/qc-service-selector
  q: A Service returns no endpoints (kubectl get endpoints shows <none>) even though three Deployment Pods are Running and Ready. What is the first thing to check?
  a: Check that each key-value pair in the Service's spec.selector matches a label on the actual Pods in the same namespace (the Pods may have additional labels).
  why: Readiness does not change a Pod's labels, so a Ready Pod can stay outside the set that the Service selects.
  cite: k8s-services
- id: cloud-and-devops/kubernetes-orchestration/deployments-replicasets-and-services/qc-max-unavailable
  q: 'What does setting maxSurge: 1 and maxUnavailable: 0 on a 3-replica Deployment enforce during a rollout?'
  a: The controller can scale to four desired replicas during the rollout and removes healthy old replicas only when it can preserve at least three available replicas (accounting for readiness and minReadySeconds), though independent failures can reduce availability below three and terminating Pods can temporarily push total Pod count above four.
  why: 'The one surge Pod supplies the spare capacity: once it is available, an old Pod can stop, and the step repeats.'
  cite: k8s-deployments
- id: cloud-and-devops/kubernetes-orchestration/deployments-replicasets-and-services/qc-gateway-vs-lb
  q: Why do teams expose ten HTTP microservices through one shared Gateway or Ingress instead of ten LoadBalancer Services?
  a: One shared edge handles host/path routing and TLS termination across all ten ClusterIP Services instead of provisioning ten separate LoadBalancer Services.
  why: Each LoadBalancer Service can bring its own billed cloud load balancer, while a shared edge needs one.
  cite: k8s-services
```
