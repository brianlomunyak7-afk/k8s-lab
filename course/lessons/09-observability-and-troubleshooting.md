# Lesson 09 — Observability and Troubleshooting

> A Pod status is a symptom, not the diagnosis. Always investigate in order: **Status → Events → Logs**.

## Why does this exist?

Things will break: bad image tags, missing ConfigMaps, crashing apps, or full nodes. Knowing the exact 3-step investigation workflow turns panic into a fast, repeatable diagnosis.

## How it works

### The 3-Step Detective Workflow

1. **Scan the room (`kubectl get pods`):** See which Pods are unhealthy (`Pending`, `CrashLoopBackOff`, `ImagePullBackOff`, `OOMKilled`).
2. **Interview witnesses (`kubectl describe pod <name>`):** Read the `Conditions` and `Events` at the bottom. This tells you *why* Kubernetes couldn't schedule, pull, or start the Pod.
3. **Read the diary (`kubectl logs <name>`):** Read what the application itself printed to `stdout`/`stderr` before crashing (use `--previous` if it already restarted).

### Common Pod Statuses

- **`Pending`:** The Scheduler can't find a fitting node (insufficient CPU/memory, or unbound PVC).
- **`ImagePullBackOff`:** Wrong image name/tag, or missing registry credentials.
- **`CrashLoopBackOff`:** The container starts, crashes, and kubelet keeps restarting it with exponential backoff.

![Troubleshooting like a detective: mystery analogy and Kubernetes diagnostic commands](../images/09-troubleshooting.svg)

> [!NOTE]
> **Under the hood:** Kubernetes Events are stored in `etcd` with a short **TTL (default 1 hour)**. They are great for live debugging, but in production you should ship logs and events to a central observability stack (Prometheus, Grafana, Loki, or OpenTelemetry).

## Hands-on lab

1. **Inspect Pods, sorted Events, and live logs in `k8s-lab`.**
   ```bash
   kubectl get pods -n k8s-lab
   kubectl get events -n k8s-lab --sort-by='.lastTimestamp'
   kubectl logs -l app=web -n k8s-lab --tail=20
   ```

2. **Exec into a running container** to verify the ConfigMap HTML inside NGINX.
   ```bash
   kubectl exec deploy/web -n k8s-lab -- cat /usr/share/nginx/html/index.html
   ```

3. **Break-fix drill: trigger a real `ImagePullBackOff` and diagnose it!**
   ```bash
   kubectl set image deployment/web web=nginx:does-not-exist -n k8s-lab
   kubectl get pods -n k8s-lab
   ```
   Wait ~15 seconds and inspect the failing Pod's events:
   ```bash
   kubectl describe pods -l app=web -n k8s-lab | tail -n 15
   ```
   Notice how the old healthy Pods stay running because the Deployment's rolling update won't delete them until the new Pod becomes Ready! Now restore it:
   ```bash
   kubectl rollout undo deployment/web -n k8s-lab
   kubectl rollout status deployment/web -n k8s-lab
   ```

> [!TIP]
> **Pro tip:** If a container is crashing so fast you can't `exec` into it, check `kubectl logs <pod> --previous` to see the exact error from the last crashed run.

## Test yourself

1. In what order should you run `get`, `describe`, and `logs`?
2. What does `ImagePullBackOff` mean?
3. What does `CrashLoopBackOff` mean, and which flag shows logs from the crashed container?
4. Why shouldn't you rely on `kubectl get events` as a permanent audit log?

<details>
<summary>See answers</summary>

1. Status (`get`) → Events (`describe`) → Logs (`logs`).
2. Kubernetes cannot pull the container image (typo in image/tag, private registry without `imagePullSecret`, or network issue).
3. The container keeps starting and crashing; use `kubectl logs <pod> --previous` to see the output before the crash.
4. Events expire after a short retention period (default 1 hour).

</details>

## What's next

You can now diagnose and fix issues. In the final lesson, let's learn how to **update apps with zero downtime, roll back mistakes, and extend Kubernetes**.
