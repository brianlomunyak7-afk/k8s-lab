# Lesson 10 — Releases, Rollbacks, and Extensions

> Change tires while the car is still moving. If the new tires are bad, swap the old ones back on in seconds.

## Why does this exist?

In production, you can't take your app offline every time you ship a new version. Deployments perform **rolling updates** by default — gradually replacing old Pods with new ones only after Readiness probes pass.

## How it works

### Rolling Updates and Rollbacks

When you update a Deployment's container image:
1. Kubernetes creates a **new ReplicaSet** and scales it up gradually.
2. Once new Pods pass their **Readiness probes**, the **old ReplicaSet** scales down.
3. If something goes wrong, `kubectl rollout undo` switches traffic back to the previous ReplicaSet immediately.

> [!WARNING]
> **Critical gotcha:** `kubectl rollout undo` only reverts Kubernetes manifests (like the container image). It does **NOT** undo database schema migrations! Always make database changes backward-compatible.

### Extending Kubernetes

- **Helm:** The package manager for Kubernetes — installs complex apps (like Prometheus or PostgreSQL) using versioned **Charts**.
- **Kustomize:** Built into `kubectl` (`kubectl apply -k`) — lets you layer environment-specific overrides (dev/staging/prod) on top of base YAML without templates.
- **CRDs (CustomResourceDefinitions):** Teach the Kubernetes API new resource types (like `Certificate` for cert-manager or `Application` for Argo CD).

![Releases, rollbacks, and extensions: pit stop analogy and Kubernetes rollouts/Helm/Kustomize/CRDs](../images/10-releases-and-extensions.svg)

> [!NOTE]
> **Under the hood:** A Deployment controls rolling update speed via `maxSurge` (how many extra Pods can be created above desired count) and `maxUnavailable` (how many Pods can be down during the update).

## Hands-on lab

1. **Trigger a zero-downtime rolling update** on the `web` container in `deployment/web`.
   ```bash
   kubectl set image deployment/web web=nginx:1.27-alpine -n k8s-lab
   kubectl rollout status deployment/web -n k8s-lab
   ```

2. **View the rollout history and the two ReplicaSets.**
   ```bash
   kubectl rollout history deployment/web -n k8s-lab
   kubectl get replicasets -n k8s-lab
   ```
   Notice that the old ReplicaSet is kept at `0` replicas specifically so `rollout undo` can scale it back up instantly!

3. **Roll back to the previous version.**
   ```bash
   kubectl rollout undo deployment/web -n k8s-lab
   kubectl rollout status deployment/web -n k8s-lab
   ```

4. **Test your skills** in the end-to-end [Capstone Challenge](../CAPSTONE.md), or clean up your practice namespace when you're done:
   ```bash
   kubectl delete namespace k8s-lab
   ```

## Test yourself

1. How does a Deployment achieve zero-downtime updates?
2. What command reverts a Deployment to its previous revision?
3. Does `kubectl rollout undo` revert database migrations?
4. What is the difference between **Helm**, **Kustomize**, and **CRDs**?

<details>
<summary>See answers</summary>

1. It scales up a new ReplicaSet gradually, waiting for Readiness probes to pass before scaling down the old ReplicaSet.
2. `kubectl rollout undo deployment/<name>`.
3. No — it only reverts the Kubernetes resource configuration.
4. **Helm** packages apps into reusable Charts; **Kustomize** overlays environment-specific patches onto base YAML; **CRDs** extend the Kubernetes API with new custom object types.

</details>

## What's next

Congratulations — you've completed all 11 lessons! Put everything together in the [Capstone Break-Fix Challenge](../CAPSTONE.md), check out the [certification study path](../CERTIFICATIONS.md), or keep the [kubectl cheatsheet](../CHEATSHEET.md) handy for daily work.
