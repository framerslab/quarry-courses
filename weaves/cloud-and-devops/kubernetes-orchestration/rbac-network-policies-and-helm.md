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
    url: https://kubernetes.io/docs/reference/access-authn-authz/rbac/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-netpol
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Network Policies'
    url: https://kubernetes.io/docs/concepts/services-networking/network-policies/
    accessed: "2026-12-23"
    license: CC BY 4.0
  - id: helm-docs
    publisher: Helm
    title: 'Helm Documentation: Charts'
    url: https://helm.sh/docs/topics/charts/
    accessed: "2026-12-23"
    license: CC BY 4.0
  - id: k8s-service-accounts
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Configure Service Accounts for Pods'
    url: https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-api-access
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Controlling Access to the Kubernetes API'
    url: https://kubernetes.io/docs/concepts/security/controlling-access/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-authorization
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Authorization'
    url: https://kubernetes.io/docs/reference/access-authn-authz/authorization/#checking-api-access
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Checking API access
  - id: k8s-netpol-task
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Declare Network Policy'
    url: https://kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: k8s-netpol-status
    publisher: Kubernetes Authors
    title: 'Kubernetes Enhancement Proposal 2943: NetworkPolicy status'
    url: https://github.com/kubernetes/enhancements/blob/master/keps/sig-network/2943-networkpolicy-status/README.md#motivation
    accessed: "2026-12-24"
    license: Apache-2.0
    section: Motivation
  - id: k8s-dns-debug
    publisher: Kubernetes Authors
    title: 'Kubernetes Documentation: Debugging DNS Resolution'
    url: https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/#is-dns-service-up
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Is DNS service up?
  - id: eks-network-security
    publisher: Amazon Web Services
    title: 'Amazon EKS Best Practices Guide: Network security'
    url: https://docs.aws.amazon.com/eks/latest/best-practices/network-security.html#iam-network-policy
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: Network policy
  - id: vpc-sg-rules
    publisher: Amazon Web Services
    title: 'Amazon VPC User Guide: Security group rules'
    url: https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html#security-group-referencing
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: Security group referencing
  - id: helmfile-environments
    publisher: Helmfile
    title: 'Helmfile Documentation: Environments'
    url: https://helmfile.readthedocs.io/en/latest/environments/
    accessed: "2026-12-24"
    license: MIT
  - id: helm-template
    publisher: Helm
    title: 'Helm Documentation: helm template'
    url: https://helm.sh/docs/helm/helm_template/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: helm-diff
    publisher: databus23
    title: 'Helm Diff Plugin: README'
    url: https://github.com/databus23/helm-diff
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: helm-upgrade
    publisher: Helm
    title: 'Helm Documentation: helm upgrade'
    url: https://helm.sh/docs/helm/helm_upgrade/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: helm-using
    publisher: Helm
    title: 'Helm Documentation: Using Helm'
    url: https://helm.sh/docs/intro/using_helm/#helm-upgrade-and-helm-rollback-upgrading-a-release-and-recovering-on-failure
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: '''helm upgrade'' and ''helm rollback'': Upgrading a Release, and Recovering on Failure'
---

# RBAC, network policies and Helm

## In plain words

Production Kubernetes clusters restrict API server permissions with least-privilege RBAC [src:k8s-rbac], filter Pod-to-Pod traffic with default-deny NetworkPolicies [src:eks-network-security], and package reusable manifests across environments with versioned Helm charts. [src:helm-docs] [src:helmfile-environments]

Every Pod runs under a Kubernetes ServiceAccount. Under RBAC, that account may use an API verb on a resource only when some RoleBinding or ClusterRoleBinding that applies to it grants the permission. [src:k8s-service-accounts] [src:k8s-rbac] A RoleBinding grants permissions within one namespace by referencing either a Role in that namespace or a reusable ClusterRole, whereas a ClusterRoleBinding spans the whole cluster. [src:k8s-rbac] Setting automountServiceAccountToken: false on dedicated ServiceAccounts that do not call the Kubernetes API stops kubelet from mounting a token inside their Pods, unless a Pod's own setting turns it back on. [src:k8s-service-accounts]

By default, every Pod in a cluster can send network packets to every other Pod across namespaces. [src:eks-network-security] [src:k8s-netpol] NetworkPolicies are firewall rules for traffic between Pods inside the cluster, much as VPC security groups control traffic between instances. [src:eks-network-security] [src:vpc-sg-rules] Starting each application namespace with a default-deny NetworkPolicy and explicitly permitting only required ingress/egress paths (plus UDP/TCP port 53 to kube-dns or CoreDNS in the kube-system namespace) restricts Pod-to-Pod traffic when enforced by a policy-capable CNI [src:eks-network-security] [src:k8s-dns-debug] [src:k8s-netpol], while Helm charts bundle Deployments, Services, RBAC, and NetworkPolicies into versioned templates parameterized by per-environment values.yaml files. [src:helm-docs] [src:helmfile-environments]

## Picture

```quarry-visual
caption: RBAC evaluates a request from the Pod's ServiceAccount against the combined permissions granted by all applicable RoleBindings and ClusterRoleBindings (one binding is illustrated here). [src:k8s-rbac]
alt: Left-to-right flowchart illustrating one binding from ServiceAccount to RoleBinding, to Role granting get on pods, branching at the Matches? diamond to Allow (illustrative 200) or Deny (illustrative 403).
text: 'Kubernetes RBAC is additive across all applicable RoleBindings and ClusterRoleBindings [src:k8s-rbac]: if no RBAC rule matches, RBAC does not allow the request (returning 403 Forbidden unless another configured authorizer allows it), while an authorized request proceeds to handling, with admission checks where applicable (the illustrated get request skips admission, simplified here as 200). [src:k8s-api-access]'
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
  alt: 'Flowchart illustrating a single binding from ServiceAccount to RoleBinding to Role get pods to Matches? diamond: Yes leads to Allow (illustrative 200) and No leads to Deny (illustrative 403).'
```

![Flowchart illustrating a single binding from ServiceAccount to RoleBinding to Role get pods to Matches? diamond: Yes leads to Allow (illustrative 200) and No leads to Deny (illustrative 403).](./assets/diagrams/rbac-network-policies-and-helm-picture-1.svg)

## Why it works

Leaving clusters on the default flat Pod network and binding workloads to cluster-admin lets an attacker who takes over a public frontend read Secrets from every namespace and reach production databases. [src:k8s-rbac] [src:eks-network-security] Manifests copied by hand for each environment can drift apart until a rule that staging has is missing in production.

## The rule

Give each workload its own namespace-scoped ServiceAccount and least-privilege Role, enforce default-deny NetworkPolicies with explicit allow rules, and render repeatable cluster manifests through versioned Helm charts. [src:k8s-rbac] [src:eks-network-security] [src:helm-docs]

## How to do it

1. Create one dedicated ServiceAccount per app, name it as serviceAccountName in the app's Pod template, disable automountServiceAccountToken when API access is unneeded, and bind only namespace-scoped Roles. [src:k8s-rbac] [src:k8s-service-accounts]
2. Verify permissions from an account that may impersonate the ServiceAccount, such as a cluster administrator: kubectl auth can-i get secrets --namespace=prod --as=system:serviceaccount:prod:orders-sa. [src:k8s-authorization]
3. Apply a default-deny ingress/egress NetworkPolicy in each application namespace (on a CNI that enforces NetworkPolicies), but not in kube-system, where cluster DNS runs, then allow only needed Pod selectors and DNS port 53 to kube-system. [src:k8s-netpol] [src:eks-network-security] [src:k8s-dns-debug]
4. Bundle Deployment, Service, RBAC, and NetworkPolicy manifests into a Helm chart [src:helm-docs], and inspect rendered YAML with helm template or helm diff [src:helm-template] [src:helm-diff] before helm upgrade --install. [src:helm-upgrade]

## Worked example

```quarry-example
- id: cloud-and-devops/kubernetes-orchestration/rbac-network-policies-and-helm/rbac-and-netpol
  title: Namespace-scoped ServiceAccount, RBAC RoleBinding, and Pod ingress NetworkPolicy
  code: |-
    apiVersion: v1
    kind: ServiceAccount
    metadata: { name: orders-sa, namespace: prod }
    # In the orders-api Deployment in prod: spec.template.spec.serviceAccountName: orders-sa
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
  text: 'These declarative manifests emit no runtime output. The orders-api Pods run as orders-sa only when their Deployment names it as serviceAccountName; otherwise they use the namespace''s default ServiceAccount. [src:k8s-service-accounts] The RoleBinding grants system:serviceaccount:prod:orders-sa get and list on ConfigMaps in prod (whether other resources such as Secrets are denied depends on all other RoleBindings and ClusterRoleBindings in the cluster). [src:k8s-rbac] The NetworkPolicy selects app: orders-db in prod with policyTypes: [Ingress] and allows ingress from matching app: orders-api Pods in prod on TCP 5432; standard Kubernetes NetworkPolicies are additive, so other ingress NetworkPolicies cannot revoke this allowance, though enforcement requires a policy-capable CNI and source egress policies on orders-api can still block the connection. [src:k8s-netpol]'
```

## Trace

```quarry-trace
caption: Compare Kubernetes security and packaging primitives across four operational needs.
columns:
- Kubernetes feature
- Scope
- Security or delivery effect
rows:
- cells:
  - Role or ClusterRole + RoleBinding
  - Single namespace
  - Grants rules of a Role or ClusterRole in one namespace
  text: Least privilege depends on the rules in the role, not on the binding alone, so read what a reused ClusterRole grants before you bind it. [src:k8s-rbac]
- cells:
  - NetworkPolicy
  - Pods matching podSelector
  - In each direction that a policy covers, limits the selected Pods to allowed traffic
  text: Requires a policy-enforcing CNI plugin such as Cilium or Calico. [src:k8s-netpol] [src:k8s-netpol-task]
- cells:
  - helm template / diff
  - Pre-deploy CI check
  - Renders manifests locally; diff plugin compares against a release
  text: The diff shows a removed rule or a changed image before anything in the cluster changes. [src:helm-template] [src:helm-diff]
- cells:
  - helm rollback <rel> <rev>
  - Versioned Helm release
  - Restores previous manifest revision
  text: The rollback itself is recorded as a new revision, so a wrong rollback can be rolled back too. [src:helm-using]
```

## The trap

Applying a NetworkPolicy on a cluster whose CNI network plugin does not enforce NetworkPolicies succeeds without an error, and the policy blocks nothing. [src:k8s-netpol] [src:k8s-netpol-status] Verify with a live test. Before any policy is in place, confirm that two test Pods both reach the port. Then apply the whole set, with egress to that port open for both Pods, and confirm that only the allowed one connects. [src:k8s-netpol-task]

## Quick checks

```quarry-quick
- id: cloud-and-devops/kubernetes-orchestration/rbac-network-policies-and-helm/qc-role-vs-clusterrole
  q: When should you use a Role and RoleBinding instead of a ClusterRoleBinding for an application ServiceAccount?
  a: Whenever the application only needs permissions inside a single namespace, scoping those RBAC rules to that namespace instead of granting them cluster-wide.
  why: If that ServiceAccount's token leaks, whoever holds it can use those rules in one namespace only.
  cite: k8s-rbac
- id: cloud-and-devops/kubernetes-orchestration/rbac-network-policies-and-helm/qc-egress-dns
  q: After adding a default-deny egress NetworkPolicy to a namespace, Pods suddenly fail to resolve internal Service names. What rule was forgotten?
  a: An egress rule permitting UDP and TCP port 53 traffic to kube-dns / CoreDNS in kube-system.
  why: A client looks a Service name up before it connects, so blocked DNS can look like every Service failing at once.
  cite: k8s-netpol
- id: cloud-and-devops/kubernetes-orchestration/rbac-network-policies-and-helm/qc-helm-purpose
  q: What problem do Helm charts solve when deploying the same microservice to dev, staging, and production clusters?
  a: They template shared Kubernetes manifests once and inject environment-specific overrides via values files while versioning releases for upgrades and rollbacks.
  why: A fix is made once in the shared template, and each environment gets it when it upgrades to that chart version.
  cite: helm-docs
```
