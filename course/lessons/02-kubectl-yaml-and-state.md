# Lesson 02 — kubectl, YAML, and Desired State

> Don't tell Kubernetes *how* to do something step-by-step. Tell it *what* you want, and let it figure out the how.

## Why does this exist?

Imperative scripts ("create container X, check if it's up, if not...") break when anything unexpected happens. Declarative YAML describes the end state you want — Kubernetes figures out how to get there and keeps it that way.

## How it works

### Imperative vs. Declarative

- **Imperative** (`kubectl run ...`, `kubectl create ...`): Great for quick one-off experiments, but hard to reproduce or track in Git.
- **Declarative** (`kubectl apply -f ...`): You write a YAML manifest describing the desired state, commit it to Git, and apply it. Running `kubectl apply` again is **idempotent** — if nothing changed, Kubernetes does nothing.

### Anatomy of a Kubernetes YAML manifest

Every Kubernetes manifest has four top-level fields:
1. `apiVersion` — Which API group/version (e.g., `v1` for Pods, `apps/v1` for Deployments)
2. `kind` — What resource type (`Pod`, `Deployment`, `Service`, `ConfigMap`)
3. `metadata` — Name, namespace, and **labels** (key-value tags like `app: web`)
4. `spec` — The desired state (container image, ports, replicas, etc.)

![kubectl, YAML, and desired state: online ordering analogy and Kubernetes flow](../images/02-kubectl-and-state.svg)

> [!NOTE]
> **Under the hood:** How does `kubectl apply` know what changed? It performs a **3-way merge** between: (1) your local YAML file, (2) the live object in the cluster, and (3) the `kubectl.kubernetes.io/last-applied-configuration` annotation stored on the object. That's why you shouldn't mix `kubectl edit` and `kubectl apply` on the same fields!

## Hands-on lab

1. **Create the `k8s-lab` namespace** (if you haven't already).
   ```bash
   kubectl apply -f manifests/namespace.yaml
   ```

2. **Preview what `kubectl apply` will do without changing anything (`--dry-run`).**
   ```bash
   kubectl apply -f manifests/pod.yaml --dry-run=client -o yaml
   ```

3. **Apply the Pod manifest.**
   ```bash
   kubectl apply -f manifests/pod.yaml
   ```

4. **Check status with `get` and inspect details with `describe`.**
   ```bash
   kubectl get pods -n k8s-lab
   kubectl describe pod hello-pod -n k8s-lab
   ```
   Look at the `Events:` section at the bottom of `describe` — it tells the story of scheduling, image pulling, and container startup.

5. **Filter by labels.**
   ```bash
   kubectl get pods -n k8s-lab -l app=hello
   ```

6. **Clean up the standalone Pod** before moving on.
   ```bash
   kubectl delete -f manifests/pod.yaml
   ```

> [!TIP]
> **Pro tip:** Use `kubectl explain pod.spec.containers` to read the official API docs right in your terminal — no browser needed.

## Test yourself

1. What is the difference between imperative and declarative commands?
2. What are the four top-level fields in every Kubernetes YAML file?
3. What happens if you run `kubectl apply -f manifests/pod.yaml` twice in a row?
4. When should you use `kubectl get` vs `kubectl describe`?

<details>
<summary>See answers</summary>

1. Imperative commands tell Kubernetes *what action to take right now* (`kubectl run`). Declarative commands give Kubernetes a *desired end state* (`kubectl apply -f`), and Kubernetes reconciles toward it.
2. `apiVersion`, `kind`, `metadata`, and `spec`.
3. Nothing changes — `apply` is idempotent. If the live state already matches the YAML, Kubernetes reports `unchanged`.
4. `kubectl get` gives a quick summary table; `kubectl describe` gives the full details, conditions, and recent `Events` for troubleshooting.

</details>

## What's next

You know how to declare state with YAML. Next, let's look at **Pods** and the **workloads** (Deployments, ReplicaSets, StatefulSets, DaemonSets, Jobs) that manage them.
