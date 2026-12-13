# Lesson 01 — How a Cluster Works

> A Kubernetes cluster is like a well-run company — different roles, clear responsibilities, and a system that keeps running even when surprises happen.

## Why does this exist?

A cluster splits work into a brain (the **control plane**) that makes decisions and workers (**nodes**) that run your apps. If a worker crashes, the brain moves work elsewhere. This separation is what makes Kubernetes resilient.

## How it works

A **cluster** has a **control plane** (management) and **worker nodes** (the work floor).

### The control plane

- **API server (`kube-apiserver`):** The front door — every `kubectl` command, controller, and node talks to it over HTTPS. Nothing talks to `etcd` directly.
- **etcd:** The master filing cabinet — a distributed key-value store that holds the entire cluster's desired and actual state.
- **Scheduler (`kube-scheduler`):** The matchmaker — watches for newly created Pods with no node assigned and picks the best node based on CPU/memory, affinity, and constraints.
- **Controller Manager (`kube-controller-manager`):** The fix-it crew — runs control loops (Deployment, ReplicaSet, Node controllers) that compare desired state with reality and close any gaps.

### The reconciliation loop

The core idea of Kubernetes:
1. Check the **desired state** in `etcd`
2. Check the **actual state** running on nodes
3. **Fix the gap** (create, update, or delete resources)
4. **Repeat forever**

You say "I want 3 copies" and the loop makes it happen — and keeps it that way even if a container crashes at 3 AM.

### Worker nodes

Each **node** runs:
- **kubelet:** The team lead that watches the API server for Pods assigned to its node and ensures their containers are running and healthy.
- **Container runtime (`containerd`):** The engine that actually pulls images and starts/stops containers.
- **kube-proxy:** Maintains network rules on the node so Services can route traffic to Pods.

### What happens when you deploy

1. **kubectl** sends a request to the **API server**, which validates it and stores the desired state in **etcd**.
2. A **controller** notices the new object and creates Pods; the **scheduler** picks the best node for each Pod.
3. The **kubelet** on that node starts the containers; the **reconciliation loop** keeps correcting drift.

![Cluster architecture and the path from desired state to a running Pod](../images/01-cluster-architecture.svg)

> [!NOTE]
> **Under the hood:** Components don't poll the API server in a tight loop. Instead, they use **List-Watch** (HTTP long-lived streams) backed by **Informers** with local caches. When `etcd` changes, the API server pushes events immediately to interested controllers and kubelets.

## Hands-on lab

1. **Check your cluster's nodes with extra details.**
   ```bash
   kubectl get nodes -o wide
   ```
   You should see `STATUS: Ready`, the Kubernetes version, internal IP, OS, and container runtime (`containerd://...`).

2. **Look at the control plane components** running in `kube-system`.
   ```bash
   kubectl get pods -n kube-system
   ```
   You should see `etcd-*`, `kube-apiserver-*`, `kube-scheduler-*`, and `kube-controller-manager-*` (plus `coredns-*` and `kindnet-*` for networking).

3. **See the API server address.**
   ```bash
   kubectl cluster-info
   ```

4. **Watch the API server's health endpoints.**
   ```bash
   kubectl get --raw='/readyz?verbose'
   ```
   This shows the live readiness checks of the control plane itself!

## Test yourself

1. What's the difference between the control plane and worker nodes?
2. You want 5 copies of an app. One crashes. What happens?
3. Why does every request go through the API server?
4. What is the reconciliation loop?

<details>
<summary>See answers</summary>

1. The control plane makes decisions (API server, etcd, scheduler, controllers). Worker nodes run containers, each managed by a kubelet.
2. A controller detects the gap (4 running vs 5 desired), creates a replacement Pod, the scheduler picks a node, and the kubelet starts it. Automatic.
3. Single point of coordination — one place to authenticate, authorize, validate schemas, and control access to `etcd`.
4. Continuously comparing desired vs. actual state, fixing differences, and repeating. It's what makes Kubernetes self-healing.

</details>

## What's next

You've seen how the cluster is organized. Next, you'll learn how to talk to it using `kubectl` and YAML.
