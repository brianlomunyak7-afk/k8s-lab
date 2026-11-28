# Lesson 02 — kubectl, YAML, and Desired State

> You don't tell Kubernetes how to do things. You tell it what you want, and it figures out the rest.

## Why does this exist?

Before Kubernetes, deploying meant SSHing into servers and running commands by hand — every server drifting into a unique snowflake. YAML manifests fix this: describe what you want in a file, Kubernetes makes it real, the file goes into version control. You declare WHAT you want, not HOW. This is **desired state**.

## How it works

### kubectl commands

**`apply -f FILE`** creates or updates a resource. **`get`** shows a summary table. **`describe`** shows full details plus events (go-to for debugging). **`delete`** removes a resource. **`explain`** shows field docs for any type.

### YAML manifests

```yaml
apiVersion: v1          # API version
kind: Pod               # Resource type
metadata:               # Name and labels
  name: hello-pod
  namespace: k8s-lab
  labels:
    app: hello
spec:                   # Desired state
  containers:
  - name: hello
    image: nginx:latest
```

**`apiVersion`** + **`kind`** identify the resource type. **`metadata`** names it. **`spec`** describes desired state. Use spaces for indentation, not tabs.

### Desired state, labels, and namespaces

`kubectl apply` compares desired with actual state and only changes what's different — applying the same file twice is safe. **Labels** are key-value tags (`app: hello`, `env: production`); **selectors** find resources by label. The `-n` flag specifies a **namespace**, keeping resources separated. This course uses `k8s-lab`.

![Applying a manifest and comparing desired with actual state](../images/02-kubectl-and-state.svg)

## Hands-on lab

1. **Create the course namespace.**
```bash
kubectl apply -f manifests/namespace.yaml
```

2. **Deploy your first pod.**
```bash
kubectl apply -f manifests/pod.yaml
```

3. **Check status.** You should see `hello-pod` with `STATUS: Running`.
```bash
kubectl get pods -n k8s-lab
```

4. **Inspect the pod.** Check the `Events` section at the bottom for debugging info.
```bash
kubectl describe pod hello-pod -n k8s-lab
```

5. **Clean up.**
```bash
kubectl delete -f manifests/pod.yaml
```

## Test yourself

1. What's the difference between `kubectl get` and `kubectl describe`?
2. You apply the same YAML twice. What happens?
3. A pod is stuck in `Pending`. What do you do?
4. Why do labels matter?

<details>
<summary>See answers</summary>

1. `get` shows a summary table. `describe` shows full config plus events — use it for debugging.
2. Nothing changes. Kubernetes reports `unchanged` because desired and actual state match.
3. Run `kubectl describe pod <name> -n <namespace>` and check the Events section.
4. Labels let you organize and select resources. Services use selectors to route traffic to matching pods.

</details>

## What's next

You can talk to the cluster and define resources in YAML. Next: Pods — the building block that runs your containers.
