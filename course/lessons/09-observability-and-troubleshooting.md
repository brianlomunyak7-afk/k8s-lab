# Lesson 09 — Observability and Troubleshooting

> When something breaks, you don't guess — you investigate.

## Why does this exist?

When an app stops working in Kubernetes, there are dozens of possible causes. Without a systematic approach, you'll waste hours guessing. Kubernetes gives you structured signals — statuses, events, and logs — that tell you exactly what happened and when.

## How it works

Troubleshooting is detective work: scan the room, interview the witness, read the diary.

**`kubectl get`** — quick status overview. **`kubectl describe`** — full story plus timestamped **events**. **`kubectl logs`** — what the container printed (add `--previous` for a crashed container's last words).

A pod can show `Running` but still be broken — if READY shows `0/1`, the readiness probe is failing.

**Common statuses:** **Pending** = scheduler can't place the Pod. **CrashLoopBackOff** = app keeps crashing on restart. **ImagePullBackOff** = wrong image name or missing registry credentials.

**The golden rule:** Status, then Events, then Logs.

![Observability signals and a step-by-step troubleshooting loop](../images/09-troubleshooting.svg)

## Hands-on lab

Create a broken Pod on purpose, then use the detective flow to diagnose it.

1. **Create a Pod with a bad image:**
   ```bash
   kubectl run broken-demo --image=nginx-image-does-not-exist -n k8s-lab
   ```

2. **Describe the Pod — check Events:**
   ```bash
   kubectl describe pod broken-demo -n k8s-lab
   ```
   Scroll to Events — you'll see `Failed to pull image` and `ErrImagePull`.

3. **Check logs, then list events:**
   ```bash
   kubectl logs broken-demo -n k8s-lab
   kubectl get events -n k8s-lab --sort-by=.metadata.creationTimestamp
   ```
   Logs are empty — the container never started. The events tell the full story.

4. **Clean up:**
   ```bash
   kubectl delete pod broken-demo -n k8s-lab
   ```

## Test yourself

1. A Pod is stuck in `Pending`. What does that mean and where do you look next?
2. Your teammate says "the app is crashing." What three commands, in what order?
3. What does `kubectl logs --previous` show that regular `kubectl logs` does not?
4. `CrashLoopBackOff` — root cause or symptom?

<details>
<summary>Answers</summary>

1. The scheduler can't place the Pod on a node. Run `kubectl describe pod <name>` and check Events for scheduling errors.
2. `kubectl get pods` (status), `kubectl describe pod <name>` (events), `kubectl logs <name>` (app output).
3. Logs from the last crashed container. Regular `logs` shows only the current container's output.
4. Symptom. It means "keeps crashing and restarting." Run `kubectl logs <pod> --previous` to find the actual cause.

</details>

## What's next

You can debug failures — now learn how to safely ship updates with [Lesson 10: Releases and Extensions](10-releases-and-extensions.md).
