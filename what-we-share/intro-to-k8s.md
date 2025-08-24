# Introduction to Kubernetes <!-- omit in toc -->

Table of contents

- [What is it?](#what-is-it)
- [Prerequisites](#prerequisites)
- [Declarative design](#declarative-design)
- [Common resources](#common-resources)
- [Tools](#tools)
- [AOB](#aob)
- [Checkpoints](#checkpoints)
- [Reference](#reference)

## What is it?

Kubernetes (K8S) automates administrative work that will make sure containerized applications running correctly

K8s can:

- Monitor applications
- Decide which server(s) applications deploy to
- Restart applications when they fail
- Scale applications based on CPU and memory usage
- Generate or renew certificates for HTTPS
- Provide manifests that set up virtual networks
- And more

## Prerequisites

- What is Virtual Machine?
  - supervisor
  - GuestOS vs HostOS
- What is Container?
  - container runtime engine and/or container runtime
  - cgroup V2
  - namespace
- What is infrastructure as code? What is declarative infrastructure?
- What is CloudNative?

## Declarative design

Everything in K8s is a resource

A resource is defined by a manifest file in YAML format

Resources can modify other resources by matching annotations

## Common resources

- configmaps
  - Configuration management
- **deployments**
  - Abstraction of `pods` and `replicasets`
- horizontalpodautoscalers
  - Update the number of live pods based on CPU and memory usage
- **ingresses**
  - Expose pod ports to the external network
- jobs
  - A containerized application that runs once
- namespaces
  - Group resources logically
- nodes
  - Actual servers or virtual machines
- pods
  - Containerized application(s)
- replicasets
  - Increase or decrease the number of live pods
- secrets
  - Like `configmaps` but base64-encoded; values are not shown in K8s logs
- **services**
  - Abstraction of virtual network configuration

## Tools

- **kubectl**
  - Command-line tool for administration
  - Works with K8s clusters for administrative tasks
  - Extended features via plugin systems (krew)
  - See [K8s administration](../how-we-operate/kubernetes-admin.md#kubernetes-administration)

  ![kubecolor](./kubecolor.png)

  ```bash
    kubectl get pods
    kubectl describe pod smartpod-1234
    kubectl stern smartpod
    kubectl ns
    kubectl ctx
  ```

- **[VS Code plugin – Azure Kubernetes Service](https://marketplace.visualstudio.com/items?itemName=ms-kubernetes-tools.vscode-aks-tools)**
  - Plugin for VS Code and AKS for debugging
  - Provides UI features
  - See [AKS extensions](https://code.visualstudio.com/docs/azure/aksextensions)

  ![AKS UIs](vscode-aks.png)

  *- Go to `Kubernetes` -> `Clouds` -> Sign in with AD Account*

- **[Helm](https://helm.sh)**
  - Command-line tool for deployment
  - The most popular option
  - Template-based with inline scripting
  - Release management
  - This is what we currently use

- [Kustomize](https://kustomize.io)
  - Command-line tool for deployment
  - Built into `kubectl`

- [Nelm](https://github.com/werf/nelm)
  - Newer option (Sept 2024)
  - Aims to replace Helm
  - See [Nelm](https://itnext.io/finally-a-viable-helm-replacement-388d538f9e1f)

## AOB

- [VS Code plugin – Azure Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-node-azure-pack) – UIs for other commonly used Azure resources

## Checkpoints

- Name three K8s resources that make a container app callable externally
- What tools can you use to interact with K8s?
- How can you get a shell in a specific pod?

## Reference

- [Kubernetes Official Website](https://kubernetes.io)
