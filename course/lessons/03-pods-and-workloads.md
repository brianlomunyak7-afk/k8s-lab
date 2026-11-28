# Lesson 03 — Pods and workloads

> Every app needs somewhere to live. In Kubernetes, that place is a Pod.

## Why does this exist?

If you just run a container by itself, what happens when it crashes? Nothing — it stays dead. What happens when traffic spikes? Nothing — you're stuck with one copy. Containers alone have no self-healing and no scaling. That's why Kubernetes wraps containers in Pods and manages them with controllers like Deployments. The controller watches your pods and reacts: pod crashed? Start a new one. Need more capacity? Spin up more copies. Need fewer? Scale down. You declare what you want, and the controller makes it so — automatically, around the clock.

## How it works

A Pod is like an apartment in a building. The containers inside it are roommates — they share the same address (IP) and utilities (network, storage). They can talk to each other easily, but to the outside world they look like one unit. In Kubernetes, the Pod is the smallest thing the system knows how to run. You never deploy a container directly — you always wrap it in a Pod first.

A **Pod** holds one or more containers that are always scheduled together on the same machine. Most of the time you will run just one container per Pod, but sometimes a helper container (called a **sidecar**) rides along to handle logging, proxying, or other supporting tasks — for example, a sidecar might collect your app's log files and ship them to a central logging service.

Here is the important part: Pods are disposable. Think of them like paper cups, not ceramic mugs — use once, throw away, get a new one. Their IP addresses can change every time they restart. You should never rely on a Pod sticking around or keeping the same address.

So if Pods keep disappearing, who makes sure your app stays running? That is where workload controllers come in.

A **Deployment** works like a staffing agency. You tell it "always keep 3 workers on shift," and it makes that happen. If one calls in sick (crashes), the Deployment hires a replacement immediately. Use this for most stateless apps — web servers, APIs, anything where one copy is as good as another.

Behind the scenes, a Deployment creates a **ReplicaSet** — the actual headcount tracker. The ReplicaSet is the person behind the curtain counting heads — "we have 2 but we need 3, let me spin up another one." You rarely interact with a ReplicaSet directly; the Deployment manages it for you.

**In plain English:** Deployment = what you want. ReplicaSet = what makes it happen.

Not every workload fits the Deployment pattern, so Kubernetes gives you a few more options:

- **StatefulSet** — numbered parking spots. Each Pod gets a permanent identity (pod-0, pod-1, pod-2) that follows it even if restarted. Great for databases where "who you are" matters.
- **DaemonSet** — installing one security camera on every floor of a building. It runs exactly one Pod per node, which is useful for log collectors and monitoring agents.
- **Job** — hiring a contractor for a one-time task. It runs to completion and then stops. **CronJob** is the same idea on a schedule — like scheduling the cleaner to come every Tuesday.

![Deployment ownership and how a missing Pod is replaced](../images/03-pods-and-workloads.svg)

## Hands-on lab

Run these from the project root. The ConfigMap is required by the Deployment, so you apply it first.

1. Create the ConfigMap and the Deployment:

```bash
kubectl apply -f manifests/configmap.yaml
kubectl apply -f manifests/deployment.yaml
```

2. Wait for the Deployment to finish rolling out:

```bash
kubectl rollout status deployment/web -n k8s-lab
```

**You should see:** a message like `deployment "web" successfully rolled out`. This means the desired number of Pods are running.

3. Scale up to 3 replicas (tell the staffing agency you need more workers):

```bash
kubectl scale deployment/web --replicas=3 -n k8s-lab
```

4. Check how many Pods are running now:

```bash
kubectl get pods -n k8s-lab
```

**You should see:** three Pods with a `Running` status. Notice each one has a unique name — that random suffix is how Kubernetes tells them apart.

5. Scale back down to 2:

```bash
kubectl scale deployment/web --replicas=2 -n k8s-lab
```

**Notice:** one Pod will switch to `Terminating` and then disappear. The ReplicaSet noticed it had too many workers and let one go.

6. Try deleting a Pod by name and watch the ReplicaSet react:

```bash
kubectl delete pod -l app=web -n k8s-lab --wait=false && kubectl get pods -n k8s-lab -w
```

**You should see:** a replacement Pod appear almost immediately. That is the ReplicaSet doing its job — maintaining the headcount you asked for. Press Ctrl+C to stop watching.

## Test yourself

1. You run three standalone Pods (no Deployment). One crashes. What happens? How is that different from having those same Pods managed by a Deployment?
2. Why should you never connect to a Pod by its IP address long-term?
3. You need to run a database where each instance must keep its own storage. Would you use a Deployment or a StatefulSet? Why?
4. What happens if you delete a Pod that is managed by a Deployment?

<details>
<summary>See answers</summary>

1. The standalone Pod stays dead — nothing restarts it. With a Deployment, the ReplicaSet notices the count dropped from 3 to 2 and immediately creates a replacement. That's the whole point of controllers: automatic recovery.
2. Pod IPs change every time a Pod restarts. They are disposable — here today, gone tomorrow.
3. A StatefulSet, because it gives each Pod a stable identity and persistent storage that survives restarts.
4. The ReplicaSet (managed by the Deployment) notices the actual count is below the desired count and immediately creates a replacement Pod.

</details>

## What's next

Your Pods are running, but they need configuration and health monitoring — that is what lesson 04 covers.
