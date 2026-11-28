# Lesson 03 — Pods and Workloads

> Every app needs somewhere to live. In Kubernetes, that place is a Pod.

## Why does this exist?

Containers alone have no self-healing and no scaling — if one crashes, it stays dead. Kubernetes wraps containers in Pods and manages them with controllers that restart failures and scale capacity automatically.

## How it works

A **Pod** is like an apartment — containers inside are roommates sharing one address (IP) and one set of utilities (network, storage). It's the smallest deployable unit. Most Pods run one container, though sometimes a helper **sidecar** rides along for logging or proxying. Pods are disposable — paper cups, not ceramic mugs. Their IPs change on restart.

A **Deployment** is a staffing agency — "always keep 3 workers on shift." If one crashes, it hires a replacement. Use this for stateless apps. Behind the scenes, a Deployment creates a **ReplicaSet** — the headcount tracker that spins up replacements when the count drops.

Other workload types:
- **StatefulSet** — numbered parking spots. Stable identity (pod-0, pod-1) that survives restarts. Use for databases.
- **DaemonSet** — one Pod per node, always. Use for log collectors and monitoring.
- **Job / CronJob** — run-to-completion tasks, optionally on a schedule.

![Deployment ownership and how a missing Pod is replaced](../images/03-pods-and-workloads.svg)

## Hands-on lab

The ConfigMap is required by the Deployment, so apply it first.

1. **Create the ConfigMap and Deployment.**
```bash
kubectl apply -f manifests/configmap.yaml
kubectl apply -f manifests/deployment.yaml
```

2. **Wait for the rollout.**
```bash
kubectl rollout status deployment/web -n k8s-lab
```

3. **Scale to 3, then back to 2.** Watch a Pod terminate as the ReplicaSet adjusts.
```bash
kubectl scale deployment/web --replicas=3 -n k8s-lab
kubectl get pods -n k8s-lab
kubectl scale deployment/web --replicas=2 -n k8s-lab
```

4. **Delete a Pod and watch the ReplicaSet react.**
```bash
kubectl delete pod -l app=web -n k8s-lab --wait=false && kubectl get pods -n k8s-lab -w
```
A replacement appears almost immediately. Ctrl+C to stop watching.

## Test yourself

1. Three standalone Pods (no Deployment). One crashes. What happens?
2. Why never connect to a Pod by its IP long-term?
3. Database needing per-instance storage — Deployment or StatefulSet?
4. What happens if you delete a Pod managed by a Deployment?

<details>
<summary>See answers</summary>

1. It stays dead. With a Deployment, the ReplicaSet immediately creates a replacement.
2. Pod IPs change on every restart — they're disposable.
3. StatefulSet — stable identity and persistent storage that survives restarts.
4. The ReplicaSet detects the count dropped and immediately creates a replacement.

</details>

## What's next

Your Pods are running, but they need configuration and health monitoring — that's lesson 04.
