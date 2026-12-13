# Lesson 03 — Pods and Workloads

> Never run bare Pods in production. Pods are disposable — controllers are what make your app resilient.

## Why does this exist?

A single Pod has no self-healing. If the node it's on dies, or the Pod is deleted, it's gone forever. **Workloads** (Deployments, StatefulSets, DaemonSets, Jobs) wrap Pods in controllers that automatically replace failures, manage updates, and scale on demand.

## How it works

### Pods: the smallest deployable unit

A **Pod** is a wrapper around one or more containers that share the same **network IP**, **port space**, and **storage volumes**. Most Pods run a single container, though "sidecar" containers (like log shippers or proxies) can share a Pod with the main app.

### Deployments and ReplicaSets

- **Deployment:** The high-level manager you write in YAML. It handles rolling updates, rollbacks, and desired replica count.
- **ReplicaSet:** Created automatically by the Deployment. Its only job is to keep the exact number of matching Pods running at all times.

### Other workload types

- **StatefulSet:** For stateful apps (databases, queues) that need stable network names (`pod-0`, `pod-1`) and their own persistent storage.
- **DaemonSet:** Runs **one Pod on every node** (ideal for log collectors, monitoring agents, or CNI network plugins).
- **Job / CronJob:** Runs a task to completion once (`Job`) or on a schedule (`CronJob`).

![Pods and workloads: staffing agency analogy and Kubernetes controllers](../images/03-pods-and-workloads.svg)

> [!NOTE]
> **Under the hood:** Every Pod actually starts with a hidden **`pause` container** (`registry.k8s.io/pause`). Its only job is to hold open the Linux network namespace so that even if your app container crashes and restarts, the Pod keeps its IP address and network identity.

## Hands-on lab

1. **Apply the ConfigMap and Deployment.**
   ```bash
   kubectl apply -f manifests/configmap.yaml
   kubectl apply -f manifests/deployment.yaml
   ```

2. **Watch the Deployment and ReplicaSet create Pods.**
   ```bash
   kubectl get deployments,replicasets,pods -n k8s-lab
   ```

3. **Test self-healing: delete one Pod and watch it come back.**
   ```bash
   kubectl delete pod -l app=web -n k8s-lab --wait=false
   kubectl get pods -n k8s-lab -w
   ```
   Press `Ctrl+C` once you see the new Pod reach `Running`.

4. **Run a one-time Job.**
   ```bash
   kubectl apply -f manifests/job.yaml
   kubectl get jobs,pods -n k8s-lab
   ```

> [!TIP]
> **Pro tip:** You rarely interact with ReplicaSets directly. Always update the **Deployment** so it can manage ReplicaSet revisions cleanly.

## Test yourself

1. Why shouldn't you create bare Pods in production?
2. What is the relationship between a Deployment, a ReplicaSet, and a Pod?
3. When would you use a DaemonSet instead of a Deployment?
4. What happens when you delete a Pod managed by a Deployment?

<details>
<summary>See answers</summary>

1. Bare Pods are not recreated if they are deleted or if their node fails.
2. A Deployment manages a ReplicaSet, and the ReplicaSet ensures the desired number of Pods are running.
3. When you need exactly one copy of a Pod on every node in the cluster (e.g., node monitoring or log collection).
4. The ReplicaSet controller immediately notices the count dropped below desired and schedules a replacement Pod.

</details>

## What's next

Your Pods are running. Next, let's learn how to configure them cleanly and teach Kubernetes how to check if they are healthy.
