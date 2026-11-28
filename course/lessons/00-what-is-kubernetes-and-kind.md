# Lesson 00 — What Is Kubernetes and kind

> You've built an app. Now how do you actually run it — reliably, at scale, without babysitting it?

## Why does this exist?

Without Kubernetes, every deployment is manual, every failure needs a human, and scaling means more toil. Kubernetes automates all of that — running containers, restarting crashes, spreading load, and scaling on demand.

## How it works

Software **containers** are like shipping containers — standardized boxes that run the same everywhere. A **container image** is the blueprint (app plus dependencies); a running **container** is a live instance. Unlike VMs, containers share the host OS kernel, making them fast and lightweight.

**Kubernetes** (often shortened to **K8s**) is an air traffic controller for containers — deciding where each one runs, rerouting on failure, and scaling across machines. **It doesn't build your app — it runs it.** You build images with Docker, then hand them to Kubernetes.

A **cluster** is a team of computers (**nodes**) working as one system. **kind** (Kubernetes IN Docker) is a flight simulator — a real cluster on your laptop using Docker containers as nodes. **kubectl** ("kube-control") is your CLI remote control for the cluster.

![kind and Kubernetes: two diagrams showing the local cluster and its startup flow](../images/00-kind-and-kubernetes.svg)

## Hands-on lab

After following the [install guide](../INSTALL.md), verify everything is working.

1. **Check that your kind cluster exists.**
```bash
kind get clusters
```
You should see `beginner-lab`. If not, go back to the root README and run setup.

2. **Confirm kubectl is pointed at the right cluster.**
```bash
kubectl config current-context
```
You should see `kind-beginner-lab`.

3. **See the nodes in your cluster.**
```bash
kubectl get nodes
```
You should see one node with `STATUS` of `Ready`.

## Test yourself

1. Why is it valuable that containers run the same everywhere?
2. Does Kubernetes build your application image?
3. If kind runs Kubernetes inside Docker, is it "real" Kubernetes?
4. What's the relationship between kubectl and the cluster?

<details>
<summary>See answers</summary>

1. It eliminates "works on my machine" problems — the same container runs identically everywhere.
2. No. Kubernetes only runs and manages containers. You build images separately with Docker.
3. Yes — kind runs the actual Kubernetes code. The only difference is that "machines" are Docker containers.
4. kubectl is the CLI client that sends requests to the Kubernetes API.

</details>

## What's next

You have a running cluster. Next, let's pop the hood and see how it works on the inside.
