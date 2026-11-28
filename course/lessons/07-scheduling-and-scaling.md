# Lesson 07 — Scheduling and Scaling

> Kubernetes doesn't just run your app — it figures out the best place to run it and how many copies you need.

## Why does this exist?

50 pods, 10 nodes, some with GPUs, some without. Some pods need lots of memory, others barely use any. Placing each pod by hand is impossible — and you'd redo it every time a node goes down. The scheduler automates placement. The autoscaler adjusts pod count on demand.

## How it works

The **scheduler** is like a hotel front desk — when a guest (pod) arrives with a reservation ("I need a king bed"), the desk assigns them to a room (node) that fits. No room? They wait in the lobby (`Pending`).

### Requests and limits

**Requests** are your reservation: "I need 256MB RAM and 0.5 CPU." The scheduler uses this to find a node with room. **Limits** are the max occupancy sign: "No more than 512MB and 1 CPU."

- **Memory over limit** → killed (OOMKilled). Memory can't be shared.
- **CPU over limit** → throttled (slowed down, not killed).

**Heads up:** No requests set? The scheduler thinks you need zero — it'll place you on overloaded nodes. No limits? Your container can starve its neighbors. Always set at least requests.

### HPA (autoscaling)

A **Horizontal Pod Autoscaler** watches metrics and adjusts replica count — like a restaurant manager opening registers when the queue grows. It reads from **metrics-server** (a cluster add-on). No metrics-server = nothing to watch.

**Heads up:** HPA scales pod count, not node count. It can't add machines.

### Taints, tolerations, and affinity

**Taints** mark nodes as VIP-only ("special pods only"). **Tolerations** are the VIP pass that lets a pod sit there. **Node affinity** is a preference — soft ("near the window if possible") or hard ("window or nothing").

![Scheduler placement and the HPA replica-count loop](../images/07-scheduling-and-scaling.svg)

## Hands-on lab

1. See which nodes your pods run on:

```bash
kubectl get pods -n k8s-lab -o wide
```

2. Inspect scheduling details:

```bash
kubectl describe pod -n k8s-lab -l app=web
```

**Look for:** the `Scheduled` event and the `Requests`/`Limits` section.

3. Check node resource capacity:

```bash
kubectl describe nodes | grep -A 5 "Allocated resources"
```

4. See what happens when a pod can't be scheduled:

```bash
kubectl run too-big --image=nginx:alpine --restart=Never -n k8s-lab --overrides='{"spec":{"containers":[{"name":"too-big","image":"nginx:alpine","resources":{"requests":{"memory":"999Gi"}}}]}}'
```

5. Check why it's stuck:

```bash
kubectl describe pod too-big -n k8s-lab | tail -5
```

**You should see:** Unschedulable — no node has 999Gi. Clean up: `kubectl delete pod too-big -n k8s-lab`.

## Test yourself

1. What's the difference between a resource request and a limit?
2. Memory over limit vs CPU over limit — what happens in each case?
3. What does the HPA scale — pods or nodes?
4. A node has taint `gpu=true:NoSchedule`. What does a pod need to land there?

<details>
<summary>See answers</summary>

1. Request = minimum to get scheduled. Limit = maximum allowed at runtime.
2. Memory: killed (OOMKilled). CPU: throttled (slowed) but keeps running.
3. Pods only. Node scaling needs a separate Cluster Autoscaler.
4. A toleration matching the taint: `{key: "gpu", value: "true", effect: "NoSchedule"}`.

</details>

## What's next

You know where pods run and how many you need. Next: who's allowed to do what — security and access control.
