# Lesson 01 — How a Cluster Works

> A Kubernetes cluster is like a well-run company — different roles, clear responsibilities, and a system that keeps running even when surprises happen.

## Why does this exist?

A cluster splits work into a brain (the control plane) that makes decisions and workers (nodes) that run your apps. If a worker crashes, the brain moves work elsewhere. This separation is what makes Kubernetes resilient.

## How it works

A **cluster** has a **control plane** (management) and **worker nodes** (the work floor).

### The control plane

The **API server** is the front door — every request goes through it. **etcd** ("et-see-dee") is the master filing cabinet — the single source of truth for the entire cluster. The **scheduler** picks the best node for new work based on resources and constraints. **Controllers** are the fix-it crew — each one compares the plan with reality and closes any gaps.

### The reconciliation loop

The core idea of Kubernetes: (1) check the desired state in etcd, (2) check what's actually running, (3) fix the gap, (4) repeat forever. You say "I want 3 copies" and the loop makes it happen — and keeps it that way.

### Worker nodes

Each **node** has a **kubelet** (team lead) that takes instructions from the control plane and uses a **container runtime** (like containerd) to start and stop containers.

### What happens when you deploy

1. **kubectl** sends a request to the **API server**, which stores desired state in **etcd**
2. A **controller** notices and the **scheduler** picks the best node
3. The **kubelet** starts the container; the **reconciliation loop** keeps correcting drift

![Cluster architecture and the path from desired state to a running Pod](../images/01-cluster-architecture.svg)

## Hands-on lab

1. **Check your cluster's nodes.**
```bash
kubectl get nodes -o wide
```
You should see one node with `STATUS: Ready`.

2. **Look at the control plane components** running in `kube-system`.
```bash
kubectl get pods -n kube-system
```
You should see `etcd-*`, `kube-apiserver-*`, `kube-scheduler-*`, and `kube-controller-manager-*`.

3. **See the API server address.**
```bash
kubectl cluster-info
```

## Test yourself

1. What's the difference between the control plane and worker nodes?
2. You want 5 copies. One crashes. What happens?
3. Why does every request go through the API server?
4. What is the reconciliation loop?

<details>
<summary>See answers</summary>

1. The control plane makes decisions (API server, etcd, scheduler, controllers). Worker nodes run containers, each managed by a kubelet.
2. A controller detects the gap, the scheduler picks a node, the kubelet starts a replacement. Automatic.
3. Single point of coordination — one place to authenticate, validate, and control access to etcd.
4. Continuously checking desired vs. actual state, fixing differences, and repeating. It's what makes Kubernetes self-healing.

</details>

## What's next

You've seen how the cluster is organized. Next, you'll learn how to talk to it using kubectl and YAML.
