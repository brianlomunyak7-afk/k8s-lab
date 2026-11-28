# Lesson 10 — Releases and Extensions

> Ship updates without breaking things — and undo them when you do.

## Why does this exist?

The old way to deploy a new version: take the app offline, swap the files, start it back up, and pray. Users experience downtime every single time. If the new version is broken, you scramble to roll back manually while everyone waits. There has to be a better way — and there is.

## How it works

Imagine changing the tires on a race car during a pit stop — but the car never actually stops. The crew swaps one tire at a time while the car keeps driving. That's a Kubernetes **rolling update**. Old pods are replaced one at a time with new ones, so your app stays online throughout the entire process. And if the new tires turn out to be flat? Hit Ctrl+Z and roll back to the previous version. No downtime, no panic.

When you update a Deployment's image, Kubernetes performs a **rolling update**. It creates new Pods with the updated image and gradually terminates the old ones. At every step, some Pods are serving traffic — your users never see downtime.

**`kubectl set image`** tells your Deployment to switch to a new container image. Right now your pods run `nginx:alpine`. You want `nginx:stable-alpine`. One command makes the swap — Kubernetes handles the rest. Track progress with **`kubectl rollout status`** — it watches until every Pod is updated or reports a problem.

Made a mistake? **`kubectl rollout undo`** is your Ctrl+Z. It reverts the Deployment to the previous revision, rolling back the same graceful way.

**Heads up:** `rollout undo` only reverts the Kubernetes resource. It does NOT undo database migrations, API changes, or anything outside the cluster. If your new version ran a migration before crashing, the database stays changed.

### The wider ecosystem

Once you're comfortable with Deployments, three tools show up everywhere:

- **Helm** is like an app store for Kubernetes. Instead of writing dozens of YAML files, you install a pre-packaged "chart" with one command. Need a database? `helm install my-db bitnami/postgresql`. Done.
- **Kustomize** is copy-paste with tweaks. You write a base configuration, then overlay small changes for each environment (dev gets fewer replicas, prod gets more memory). No templates, just patches.
- **CRDs (Custom Resource Definitions)** teach Kubernetes new vocabulary. You define a brand-new resource type, and a controller manages the real infrastructure behind it. For example, install cert-manager and you get a `Certificate` resource type. Create a Certificate object, and cert-manager automatically provisions a real TLS certificate from Let's Encrypt — no manual steps needed.

![Deployment rollout and Kubernetes extension flow](../images/10-releases-and-extensions.svg)

## Hands-on lab

You are going to perform a rolling update and then roll it back, so you can see the process in action.

1. **Update the Deployment's image:**

   ```bash
   kubectl set image deployment/web web=nginx:stable-alpine -n k8s-lab
   ```

   **Notice:** Kubernetes immediately starts creating new Pods with the `stable-alpine` image.

2. **Watch the rollout progress:**

   ```bash
   kubectl rollout status deployment/web -n k8s-lab
   ```

   **You should see:** Messages about new ReplicaSets scaling up and old ones scaling down, finishing with "successfully rolled out."

3. **Roll it back — hit Ctrl+Z:**

   ```bash
   kubectl rollout undo deployment/web -n k8s-lab
   ```

   **Notice:** Kubernetes doesn't just snap back — it performs another graceful rolling update, this time to the previous image.

4. **Confirm the rollback completed:**

   ```bash
   kubectl rollout status deployment/web -n k8s-lab
   ```

   **You should see:** The Deployment is back to its previous image, fully rolled out.

5. **Check the rollout history — see all revisions:**

   ```bash
   kubectl rollout history deployment/web -n k8s-lab
   ```

   **Notice:** Each rollout (and rollback) gets a revision number. This is how you'd target a specific version to roll back to: `kubectl rollout undo deployment/web --to-revision=1`.

6. **Verify which image is currently running:**

   ```bash
   kubectl describe deployment/web -n k8s-lab | grep Image
   ```

   **You should see:** The original `nginx:alpine` image, confirming the rollback worked.

## Test yourself

1. During a rolling update, are all old Pods terminated before new ones start? Why or why not?
2. You deployed v2 and users are reporting errors. How do you revert, and how do you confirm the rollback actually worked?
3. Your new app version ran a database migration before crashing. After `rollout undo`, is the database back to normal?
4. What is the difference between Helm and Kustomize? When might you pick one over the other?

<details>
<summary>Answers</summary>

1. No. Kubernetes replaces Pods gradually — some old Pods keep serving traffic while new ones spin up. This ensures zero downtime during the update.
2. Run `kubectl rollout undo deployment/<name>` to revert. Then confirm with `kubectl rollout status` to verify it completed, and `kubectl describe deployment | grep Image` to check the image is back to the previous version.
3. No. `rollout undo` only reverts the Kubernetes Deployment. The database migration already ran and stays in place — you'd need to handle that separately.
4. Helm packages entire applications as reusable charts (like an app store). Kustomize takes your existing YAML and applies environment-specific patches (like copy-paste with tweaks). Use Helm when installing third-party apps; use Kustomize when managing your own manifests across environments.

</details>

## What's next

That's a wrap on the course. You've gone from zero to understanding how Kubernetes runs, heals, scales, secures, and updates applications. You built a real cluster, deployed workloads, debugged failures, and rolled out updates — all on your own machine.

Ready for more? Use the [certification paths](../CERTIFICATIONS.md) to pick your next goal: KCNA, CKAD, CKA, KCSA, or CKS. Check the current exam objectives before booking, and keep experimenting in your local cluster. The best way to learn Kubernetes is to keep breaking things and fixing them.
