# Lesson 09 — Observability and Troubleshooting

> When something breaks, you don't guess — you investigate.

## Why does this exist?

"It's broken" is not a diagnosis. When an app stops working in Kubernetes, there are dozens of possible causes — wrong image name, not enough memory, failed health check, misconfigured service, network policy blocking traffic. Without a systematic approach, you'll waste hours guessing. Kubernetes gives you structured signals — statuses, events, and logs — that tell you exactly what happened and when. The key is knowing which signal to check first and what each one reveals.

## How it works

Troubleshooting in Kubernetes is detective work at a crime scene. You walk in, scan the room for anything obviously wrong, interview the witnesses, check the security camera footage, and read through personal diaries. Each step narrows down the suspect until you find the root cause.

In Kubernetes terms, that means checking resource status, reading events, and examining logs — always in that order.

Your first move is always **`kubectl get`** — think of it as scanning the room. You get a quick overview: who's here, what's their status, is anything obviously off? A Pod showing `Running` is probably fine. One showing `Pending` or `CrashLoopBackOff`? That's your lead.

Next, you **`kubectl describe`** the suspicious resource — this is like interviewing the witness. The resource itself tells you its full story, including a timeline of recent **events**. Events are your security camera footage: timestamped records of what Kubernetes did and what went wrong.

Finally, **`kubectl logs`** lets you read the app's personal diary. This is what the container actually printed while it was running (or trying to run). Add `--previous` to read the diary of a container that already crashed. And logs aren't just for crashes — if your app is running but returning wrong results, the logs often reveal why (bad config loaded, connection refused to a backend, unexpected input).

**Heads up:** A pod can show `Running` status but still be broken. If the READY column shows `0/1`, it means the readiness probe is failing — the app is alive but not ready to serve traffic. The status looks fine, but `describe` will reveal the probe failures.

**Pod statuses are symptoms, not diagnoses.** Here's what they mean:

- **Pending** — waiting in the lobby. The scheduler can't find a node to place this Pod on, maybe due to resource limits or node selectors.
- **CrashLoopBackOff** — the app keeps passing out and waking up. It starts, crashes, Kubernetes restarts it, and it crashes again. The logs will tell you why.
- **ImagePullBackOff** — can't find its uniform. The image name or tag is wrong, or the registry needs credentials you haven't provided.

**The golden rule:** Status, then Events, then Logs. Always in that order.

![Observability signals and a step-by-step troubleshooting loop](../images/09-troubleshooting.svg)

## Hands-on lab

You are going to create a Pod with a broken image name on purpose, then use the detective flow to figure out what went wrong.

1. **Create a Pod with a bad image name:**

   ```bash
   kubectl run broken-demo --image=nginx-image-does-not-exist -n k8s-lab
   ```

   **Notice:** Kubernetes accepts the request without complaint — it doesn't validate image names up front.

2. **Interview the witness — describe the Pod:**

   ```bash
   kubectl describe pod broken-demo -n k8s-lab
   ```

   **You should see:** Scroll to the `Events` section at the bottom. You'll find messages like `Failed to pull image` and `ErrImagePull`. That's your clue — the image doesn't exist.

3. **Read the diary — check the logs:**

   ```bash
   kubectl logs broken-demo -n k8s-lab
   ```

   **You should see:** Either no output or an error. Because the container never started (the image doesn't exist), there's nothing to log. This tells you the problem is *before* the app runs (image pull), not inside the app itself. When logs are empty but the pod is broken, the answer is always in the events from `describe`.

4. **Check the security camera footage — list recent events:**

   ```bash
   kubectl get events -n k8s-lab --sort-by=.metadata.creationTimestamp
   ```

   **Notice:** Events are sorted by time, so you can see the sequence: Pod created, image pull attempted, image pull failed, back-off.

5. **Clean up the broken Pod:**

   ```bash
   kubectl delete pod broken-demo -n k8s-lab
   ```

   The detective flow you just practiced — status → events → logs — works for every Kubernetes problem. It becomes muscle memory fast.

## Test yourself

1. A Pod is stuck in `Pending` status. What is Kubernetes telling you, and where would you look next?
2. Your teammate says "the app is crashing." What three commands would you run, and in what order?
3. What does `kubectl logs --previous` show that regular `kubectl logs` does not?
4. You see `CrashLoopBackOff` in `kubectl get pods`. Is that the root cause or a symptom? How would you find the actual cause?

<details>
<summary>Answers</summary>

1. `Pending` means the scheduler can't place the Pod on a node — it's waiting in the lobby. Run `kubectl describe pod <name>` and check the Events section for scheduling errors (not enough CPU, memory, or no matching node).
2. First `kubectl get pods` (scan the room for status), then `kubectl describe pod <name>` (interview the witness for events), then `kubectl logs <name>` (read the app's diary for error messages).
3. `--previous` shows logs from the last crashed container. Regular `logs` only shows the current (running) container's output, which might be empty if it just restarted.
4. `CrashLoopBackOff` is a symptom, not a cause. It means "this app keeps crashing and restarting." To find the actual cause, run `kubectl logs <pod> --previous` to read what the app printed before it crashed.

</details>

## What's next

Your app is running and you can debug it when things go wrong — now it's time to learn how to safely update it with [Lesson 10: Releases and Extensions](10-releases-and-extensions.md).
