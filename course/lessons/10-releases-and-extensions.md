# Lesson 10 — Releases and Extensions

> Ship updates without breaking things — and undo them when you do.

## Why does this exist?

The old way: take the app offline, swap files, start it back up, pray. Users get downtime every time. If the new version is broken, you scramble to roll back manually. Kubernetes automates all of this.

## How it works

Changing tires on a race car that never stops — that's a **rolling update**. When you update a Deployment's image, Kubernetes creates new Pods and gradually terminates old ones. Some Pods always serve traffic, so users never see downtime.

**`kubectl set image`** tells a Deployment to switch images. **`kubectl rollout status`** watches progress. Made a mistake? **`kubectl rollout undo`** reverts to the previous revision, rolling back the same graceful way.

> [!WARNING]
> `rollout undo` only reverts the Kubernetes resource. It does NOT undo database migrations, API changes, or anything outside the cluster.

### The wider ecosystem

- **Helm** — an app store for Kubernetes. Install pre-packaged "charts" instead of writing dozens of YAML files. `helm install my-db bitnami/postgresql` and done.
- **Kustomize** — copy-paste with tweaks. Write a base config, overlay small changes per environment (dev gets fewer replicas, prod gets more memory).
- **CRDs** — teach Kubernetes new vocabulary. Define a custom resource type with a controller behind it. Install cert-manager and you get a `Certificate` resource that auto-provisions TLS certs from Let's Encrypt.

![Deployment rollout and Kubernetes extension flow](../images/10-releases-and-extensions.svg)

## Hands-on lab

Perform a rolling update and roll it back.

1. **Update the image and watch the rollout:**
   ```bash
   kubectl set image deployment/web web=nginx:stable-alpine -n k8s-lab
   kubectl rollout status deployment/web -n k8s-lab
   ```
   New ReplicaSets scale up, old ones scale down, finishing with "successfully rolled out."

2. **Roll it back:**
   ```bash
   kubectl rollout undo deployment/web -n k8s-lab
   ```

3. **Confirm the rollback and check history:**
   ```bash
   kubectl rollout status deployment/web -n k8s-lab
   kubectl rollout history deployment/web -n k8s-lab
   ```
   Each rollout gets a revision number. Roll back to a specific one with `--to-revision=1`.

4. **Verify the current image:**
   ```bash
   kubectl describe deployment/web -n k8s-lab | grep Image
   ```
   Should show the original `nginx:alpine`.

## Test yourself

1. During a rolling update, are all old Pods terminated before new ones start?
2. Users report errors after deploying v2. How do you revert and confirm it worked?
3. After `rollout undo`, is a database migration reverted too?
4. What's the difference between Helm and Kustomize?

<details>
<summary>Answers</summary>

1. No. Pods are replaced gradually — some old ones keep serving while new ones spin up. Zero downtime.
2. `kubectl rollout undo deployment/<name>`, then `kubectl rollout status` and `kubectl describe deployment | grep Image` to confirm.
3. No. `rollout undo` only reverts the Kubernetes Deployment. Database changes stay — handle those separately.
4. Helm packages entire apps as reusable charts (great for third-party installs). Kustomize patches your existing YAML per environment (great for your own manifests).

</details>

## What's next

That's a wrap — you've gone from zero to running, healing, scaling, securing, and updating apps on your own cluster. Ready for more? Use the [certification paths](../CERTIFICATIONS.md) to pick your next goal.
