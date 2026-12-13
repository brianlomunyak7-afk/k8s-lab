# Lesson 07 — Scheduling and Scaling

> The Scheduler finds the right room for each guest. The Horizontal Pod Autoscaler opens or closes rooms based on demand.

## Why does this exist?

Without resource requests, one greedy Pod can starve every other app on a node. Without autoscaling, you either overpay for idle capacity or crash during traffic spikes.

## How it works

### Requests vs. Limits

Every container can specify CPU and memory:
- **Requests:** What the Pod is *guaranteed* (used by the **Scheduler** to pick a node with enough free capacity).
- **Limits:** The *maximum* the container is allowed to use.
  - Exceed **CPU limit** → container is **throttled** (slowed down).
  - Exceed **Memory limit** → container is **OOMKilled** (Out Of Memory killed and restarted).

### How the Scheduler picks a node

1. **Filtering:** Eliminate nodes that don't have enough CPU/memory, or fail `nodeSelector` / `taints`.
2. **Scoring:** Rank the remaining nodes (e.g., spread Pods evenly across zones/nodes) and bind the Pod to the winner.

### Horizontal Pod Autoscaler (HPA)

The **HPA** watches metrics (like CPU utilization) and automatically adjusts `replicas` on your Deployment between a `minReplicas` and `maxReplicas`.

![Scheduling and scaling: hotel analogy and Kubernetes Scheduler/HPA](../images/07-scheduling-and-scaling.svg)

> [!NOTE]
> **Under the hood:** `kubectl scale` changes `spec.replicas` on the Deployment immediately. The HPA runs a control loop (every 15 seconds by default) querying the **Metrics Server** and updating `spec.replicas` using: `desiredReplicas = ceil(currentReplicas * (currentMetric / desiredMetric))`.

## Hands-on lab

1. **Scale your `web` Deployment up to 3 replicas.**
   ```bash
   kubectl scale deployment/web --replicas=3 -n k8s-lab
   kubectl rollout status deployment/web -n k8s-lab
   kubectl get pods -n k8s-lab
   ```

2. **Check resource requests/limits on your Pods.**
   ```bash
   kubectl describe deployment web -n k8s-lab | grep -A 6 "Limits\|Requests"
   ```

3. **Scale back down to 2 replicas.**
   ```bash
   kubectl scale deployment/web --replicas=2 -n k8s-lab
   ```

> [!TIP]
> **Pro tip:** Neither the Scheduler nor HPA adds new worker nodes to your cluster. For that, you need a **Cluster Autoscaler** (or **Karpenter**) running in the cloud.

## Test yourself

1. What is the difference between `requests` and `limits`?
2. What happens if a container exceeds its **memory** limit vs. its **CPU** limit?
3. What does the Scheduler do if no node has enough free resources for a Pod?
4. Does HPA add new nodes to the cluster?

<details>
<summary>See answers</summary>

1. `requests` is the guaranteed reservation used for scheduling; `limits` is the hard ceiling.
2. Memory over limit = `OOMKilled` (terminated/restarted). CPU over limit = throttled (slowed down, not killed).
3. The Pod stays in `Pending` state until resources become available.
4. No — HPA only scales the number of **Pod replicas** up or down.

</details>

## What's next

Your apps can now scale. Next, let's lock down who and what can access your cluster using **RBAC and Security**.
