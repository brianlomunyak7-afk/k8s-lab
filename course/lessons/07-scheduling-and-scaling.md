# Lesson 07 — Scheduling and Scaling

> Kubernetes doesn't just run your app — it figures out the best place to run it and how many copies you need.

## Why does this exist?

You've got 50 pods to run and 10 nodes to run them on. Some nodes have GPUs, some don't. Some pods need lots of memory, others barely use any. How do you decide where each pod goes? Doing it by hand would be impossible — and you'd need to redo it every time a node goes down or a new pod appears. The scheduler automates this placement. And when traffic spikes, the autoscaler adjusts your pod count automatically — no human intervention needed.

## How it works

Think of it this way: the Kubernetes **scheduler** is like a hotel front desk. When a new guest (pod) arrives, the front desk looks at their reservation — "I need a king bed and a view" — and assigns them to a room (node) that fits. No room available? The guest waits in the lobby. In Kubernetes, that's exactly what the scheduler does. It reads your pod's requirements, checks which nodes have enough resources, and places the pod on the best fit.

### Resource requests and limits

When you deploy a pod, you can specify two things about resources:

**Resource requests** are your reservation. They say "I need at least 256MB of memory and 0.5 CPU cores to run." The scheduler uses requests to decide which node has enough room. If no node can satisfy the request, the pod stays `Pending`.

**Resource limits** are the maximum occupancy sign on the room door. They say "this container may not use more than 512MB of memory or 1 CPU core." Here's the important difference in what happens when a container hits the ceiling:

- **Memory limit exceeded** → the container gets evicted (kicked out). Kubernetes kills it because memory can't be shared.
- **CPU limit exceeded** → the container gets throttled (slowed down, not killed). It just runs more slowly until CPU frees up.

**In plain English:** Requests = "what I need to get in." Limits = "the max I'm allowed to use."

### Autoscaling with HPA

What happens when traffic spikes? A **Horizontal Pod Autoscaler (HPA)** watches your app's metrics (like CPU usage) and adjusts the number of pod replicas. Think of it as a restaurant manager watching the queue: "Line's getting long? Open another register. Quiet now? Close the extra one."

**Heads up:** The HPA adjusts pod COUNT, not node count. It can't conjure new machines — it just spreads your app across more (or fewer) pods on existing nodes. Node-level scaling is handled by a separate **Cluster Autoscaler** (don't worry about this for now).

### Taints, tolerations, and affinity

Sometimes you want finer control over where pods land:

**Taints and tolerations** are like VIP-only tables in a restaurant. A **taint** on a node says "special pods only — everyone else stay away." A **toleration** on a pod is the VIP pass that lets it sit at that table. Nodes with GPU hardware, for example, might be tainted so only machine-learning workloads get scheduled there.

**Node affinity** is a preference. A **soft** affinity says "I'd like to sit near the window if possible" — the scheduler tries but won't block you if it can't. A **hard** affinity says "I MUST sit near the window" — the scheduler won't place you anywhere else.

![Scheduler placement and the HPA replica-count loop](../images/07-scheduling-and-scaling.svg)

## Hands-on lab

1. **See which nodes your pods are running on.**

   ```bash
   kubectl get pods -n k8s-lab -o wide
   ```

   **Notice:** The `NODE` column tells you which node each pod was scheduled to. In a kind cluster with one node, everything lands on the same one. In a multi-node cluster, the scheduler spreads pods out.

2. **Inspect the scheduling details of a pod.**

   ```bash
   kubectl describe pod -n k8s-lab -l app=web
   ```

   **You should see:** Scroll to the `Events` section at the bottom. Look for the `Scheduled` event — it tells you which node the scheduler picked and why. Also check the `Requests` and `Limits` section under each container to see what resources were reserved.

3. **Check node resource usage.**

   ```bash
   kubectl top nodes
   ```

   **Heads up:** If you see "Metrics API not available," that's expected on many kind clusters. The metrics-server add-on isn't installed by default. It doesn't mean anything is broken — it just means autoscaling features like HPA won't work without it.

4. **See what resource capacity each node has.**

   ```bash
   kubectl describe nodes | grep -A 5 "Allocated resources"
   ```

   **Notice:** This shows you how much CPU and memory is already claimed by existing pods (via their requests) versus how much the node has total. This is what the scheduler looks at when deciding if a new pod fits.

## Test yourself

1. What's the difference between a resource request and a resource limit?
2. What happens when a container exceeds its memory limit? What about its CPU limit?
3. What does the HPA scale — pods or nodes?
4. A node has a taint `gpu=true:NoSchedule`. What does a pod need to be scheduled there?

<details>
<summary>See answers</summary>

1. A **request** is the minimum a pod needs to get scheduled — the scheduler uses it to find a suitable node. A **limit** is the maximum a container is allowed to consume at runtime.
2. Memory limit exceeded: the container is killed (OOMKilled). CPU limit exceeded: the container is throttled (slowed down) but keeps running.
3. The HPA scales **pods** (replica count). It does not add or remove nodes. Node scaling is handled by a separate Cluster Autoscaler.
4. The pod needs a **toleration** matching the taint — something like `tolerations: [{key: "gpu", value: "true", effect: "NoSchedule"}]`. Without it, the scheduler won't place the pod on that node.

</details>

## What's next

You know where pods run and how many you need. Next up: who's allowed to do what — Kubernetes security and access control.
