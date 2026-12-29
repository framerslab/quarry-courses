---
id: "49f6e793-7d4c-5744-ac0a-7c3dce1481b6"
slug: rbac-network-policies-and-helm
title: RBAC, network policies and Helm
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/kubernetes-orchestration/rbac-network-policies-and-helm
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: k8s-rbac
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Using RBAC Authorization'
    url: https://kubernetes.io/docs/reference/access-control/rbac/
    accessed: "2026-12-09"
  - id: k8s-netpol
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Network Policies'
    url: https://kubernetes.io/docs/concepts/services-networking/network-policies/
    accessed: "2026-12-09"
  - id: helm-docs
    publisher: Helm / CNCF
    title: 'Helm Documentation: Charts, Values, and Release Management'
    url: https://helm.sh/docs/topics/charts/
    accessed: "2026-12-09"
---

# RBAC, network policies and Helm

## In plain words

Production Kubernetes clusters restrict API server permissions with least-privilege RBAC, filter Pod-to-Pod traffic with default-deny NetworkPolicies, and package reusable manifests across environments with versioned Helm charts. [src:k8s-rbac] [src:k8s-netpol] [src:helm-docs]

Every Pod runs under a Kubernetes ServiceAccount whose RBAC RoleBindings limit exactly which API server verbs and resources it may call. A RoleBinding grants permissions within one namespace by referencing either a Role in that namespace or a reusable ClusterRole, whereas a ClusterRoleBinding spans the whole cluster. Setting automountServiceAccountToken: false on dedicated ServiceAccounts that do not call the Kubernetes API stops kubelet from mounting a token inside those Pods. [src:k8s-rbac]

By default, every Pod in a cluster can send network packets to every other Pod across namespaces. NetworkPolicies enforce east-west firewall rules between Pods inside the cluster, mirroring how VPC security groups isolate subnet tiers. Starting each namespace with a default-deny NetworkPolicy and explicitly permitting only required ingress/egress paths (plus UDP/TCP port 53 to kube-dns or CoreDNS in the kube-system namespace) restricts Pod-to-Pod traffic when enforced by a policy-capable CNI, while Helm charts bundle Deployments, Services, RBAC, and NetworkPolicies into versioned templates parameterized by per-environment values.yaml files. [src:k8s-netpol] [src:helm-docs]

## Picture

```quarry-visual
caption: RBAC evaluates a request from the Pod's ServiceAccount against the combined permissions granted by all applicable RoleBindings and ClusterRoleBindings (one binding is illustrated here). [src:k8s-rbac]
alt: Left-to-right flowchart illustrating one binding from ServiceAccount to RoleBinding, to Role granting get on pods, branching at the Matches? diamond to Allow (illustrative 200) or Deny (illustrative 403). [src:k8s-rbac]
text: 'Kubernetes RBAC is additive across all applicable RoleBindings and ClusterRoleBindings: if no RBAC rule matches, RBAC does not allow the request (returning 403 Forbidden unless another configured authorizer allows it), while an authorized request proceeds to handling, with admission checks where applicable (the illustrated get request skips admission, simplified here as 200). [src:k8s-rbac]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        SA[ServiceAccount] --> RB[RoleBinding]
        RB --> Role[Role: get pods]
        Role --> Q{Matches?}
        Q -->|Yes| OK[Allow 200]
        Q -->|No| No[Deny 403]
    title: Kubernetes RBAC evaluation
  alt: 'Flowchart illustrating a single binding from ServiceAccount to RoleBinding to Role get pods to Matches? diamond: Yes leads to Allow (illustrative 200) and No leads to Deny (illustrative 403). [src:k8s-rbac]'
```

![Flowchart illustrating a single binding from ServiceAccount to RoleBinding to Role get pods to Matches? diamond: Yes leads to Allow (illustrative 200) and No leads to Deny (illustrative 403).](./assets/diagrams/rbac-network-policies-and-helm-picture-1.svg)

## Why it works

Leaving clusters on the default flat Pod network and binding workloads to cluster-admin allows a vulnerability in a public frontend to read Secrets from every namespace and reach production databases. Packaging Deployment, Service, RBAC, and NetworkPolicy manifests inside a shared Helm chart defines one versioned template parameterized by per-environment values files. [src:k8s-rbac] [src:k8s-netpol]

## The rule

Give each workload its own namespace-scoped ServiceAccount and least-privilege Role, enforce default-deny NetworkPolicies with explicit allow rules, and render repeatable cluster manifests through versioned Helm charts. [src:k8s-rbac] [src:k8s-netpol] [src:helm-docs]

## How to do it

1. Create one dedicated ServiceAccount per app, disable automountServiceAccountToken when API access is unneeded, and bind only namespace-scoped Roles. [src:k8s-rbac]
2. Verify permissions with kubectl auth can-i --as=system:serviceaccount:prod:orders-sa get secrets before deploying. [src:k8s-rbac]
3. Apply a default-deny ingress/egress NetworkPolicy in each namespace (on a CNI that enforces NetworkPolicies), then allow only needed Pod selectors and DNS port 53 to kube-system. [src:k8s-netpol]
4. Bundle Deployment, Service, RBAC, and NetworkPolicy manifests into a Helm chart, and inspect rendered YAML with helm template or helm diff before helm upgrade --install. [src:helm-docs]

## Worked example

```quarry-example
- id: cloud-and-devops/kubernetes-orchestration/rbac-network-policies-and-helm/rbac-and-netpol
  title: Namespace-scoped ServiceAccount, RBAC RoleBinding, and Pod ingress NetworkPolicy
  code: |-
    apiVersion: v1
    kind: ServiceAccount
    metadata: { name: orders-sa, namespace: prod }
    ---
    apiVersion: rbac.authorization.k8s.io/v1
    kind: Role
    metadata: { name: config-reader, namespace: prod }
    rules:
      - apiGroups: [""]
        resources: ["configmaps"]
        verbs: ["get", "list"]
    ---
    apiVersion: rbac.authorization.k8s.io/v1
    kind: RoleBinding
    metadata: { name: orders-config-reader, namespace: prod }
    subjects:
      - kind: ServiceAccount
        name: orders-sa
        namespace: prod
    roleRef:
      kind: Role
      name: config-reader
      apiGroup: rbac.authorization.k8s.io
    ---
    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata: { name: db-allow-api-only, namespace: prod }
    spec:
      podSelector:
        matchLabels: { app: orders-db }
      policyTypes: [Ingress]
      ingress:
        - from:
            - podSelector:
                matchLabels: { app: orders-api }
          ports: [{ protocol: TCP, port: 5432 }]
  stdin: ""
  output: ""
  text: 'These declarative manifests emit no runtime output. The RoleBinding grants system:serviceaccount:prod:orders-sa get and list on ConfigMaps in prod (whether other resources such as Secrets are denied depends on all other RoleBindings and ClusterRoleBindings in the cluster). The NetworkPolicy selects app: orders-db in prod with policyTypes: [Ingress] and allows ingress from matching app: orders-api Pods in prod on TCP 5432; standard Kubernetes NetworkPolicies are additive, so other ingress NetworkPolicies cannot revoke this allowance, though enforcement requires a policy-capable CNI and source egress policies on orders-api can still block the connection. [src:k8s-rbac] [src:k8s-netpol]'
```

## Trace

```quarry-trace
caption: Compare Kubernetes security and packaging primitives across four operational needs. [src:k8s-rbac] [src:k8s-netpol] [src:helm-docs]
columns:
- Kubernetes feature
- Scope
- Security or delivery effect
rows:
- cells:
  - Role + RoleBinding
  - Single namespace
  - Grants rules of a Role or ClusterRole in one namespace
  text: A RoleBinding grants permissions within one namespace by referencing either a Role in that namespace or a reusable ClusterRole; least privilege depends on the rules it contains. [src:k8s-rbac]
- cells:
  - NetworkPolicy
  - Pods matching podSelector
  - Enforces east-west Pod firewall rules
  text: Requires a policy-enforcing CNI plugin such as Cilium or Calico. [src:k8s-netpol]
- cells:
  - helm template / diff
  - Pre-deploy CI check
  - Renders manifests locally; diff plugin compares against a release
  text: helm template renders chart manifests locally, and the Helm Diff plugin previews changes by comparing rendered manifests against a release or another revision. [src:helm-docs]
- cells:
  - helm rollback <rel> <rev>
  - Versioned Helm release
  - Restores previous manifest revision
  text: Records Helm release history so operators can re-apply a previous manifest revision. [src:helm-docs]
```

## The trap

Applying a NetworkPolicy on a cluster whose CNI network plugin does not enforce NetworkPolicies succeeds silently without error, leaving the applied NetworkPolicy unenforced. Always verify CNI enforcement with a live connectivity test (confirming a blocked Pod times out) when configuring cluster policies. [src:k8s-netpol]

## Quick checks

```quarry-quick
- id: cloud-and-devops/kubernetes-orchestration/rbac-network-policies-and-helm/qc-role-vs-clusterrole
  q: When should you use a Role and RoleBinding instead of a ClusterRoleBinding for an application ServiceAccount?
  a: Whenever the application only needs permissions inside a single namespace, scoping those RBAC rules to that namespace instead of granting them cluster-wide.
  why: Namespace-scoped RoleBindings restrict the bound rules to one namespace rather than every namespace in the cluster.
  cite: k8s-rbac
- id: cloud-and-devops/kubernetes-orchestration/rbac-network-policies-and-helm/qc-egress-dns
  q: After adding a default-deny egress NetworkPolicy to a namespace, Pods suddenly fail to resolve internal Service names. What rule was forgotten?
  a: An egress rule permitting UDP and TCP port 53 traffic to kube-dns / CoreDNS in kube-system.
  why: Default-deny egress blocks DNS lookups too unless port 53 to the cluster DNS service is explicitly permitted.
  cite: k8s-netpol
- id: cloud-and-devops/kubernetes-orchestration/rbac-network-policies-and-helm/qc-helm-purpose
  q: What problem do Helm charts solve when deploying the same microservice to dev, staging, and production clusters?
  a: They template shared Kubernetes manifests once and inject environment-specific overrides via values files while versioning releases for upgrades and rollbacks.
  why: Charts parameterize shared manifests through per-environment values files to render manifests for each environment.
  cite: helm-docs
```
