# Lesson 00 — What Is Kubernetes and kind

> You've built an app. Now how do you actually run it — reliably, at scale, without babysitting it?

## Why does this exist?

Picture this: you've built an app that works perfectly on your laptop. You deploy it to a server. It crashes at 3 AM — you get paged, SSH in, restart it manually. Traffic spikes on Monday — your single server melts. You add another server, but now you're copying files and running commands on two machines by hand. This is what life looks like without Kubernetes. Every deployment is manual, every failure needs a human, and scaling means more toil. Kubernetes exists to automate all of that — it runs your containers, restarts them when they crash, spreads load across machines, and scales up when demand grows. You tell it what you want, and it handles the rest, 24/7.

## How it works

Shipping containers revolutionized global trade because they're standardized boxes. It doesn't matter what's inside — electronics, furniture, food — every port and ship handles them the same way. Software **containers** work exactly like that. Your app, its libraries, its config — all packed into one standardized box that runs the same on your laptop, your colleague's laptop, and a server in the cloud.

A **container image** is the blueprint — a snapshot of your app and its dependencies. A running **container** is a live instance of that blueprint.

Each container holds your code plus everything it needs to run (runtime, libraries, config files). Unlike a virtual machine, a container shares the host's operating system kernel, making it fast and lightweight.

But once you have dozens (or hundreds) of these containers, somebody needs to coordinate them. That's where **Kubernetes** comes in. Kubernetes is like an air traffic controller for your containers. It doesn't fly the planes — it decides which runway each plane uses, reroutes traffic when something goes wrong, and keeps the whole airport running smoothly even when things get chaotic. Kubernetes is an open-source system that manages containers across multiple machines. It handles starting containers, restarting them if they crash, spreading the load across machines, and scaling up when traffic spikes.

> Kubernetes is often shortened to "K8s" — the 8 stands for the eight letters between "K" and "s."

One critical thing to understand early: **Kubernetes doesn't build your app — it runs it.** You use something like Docker to build your container image. Then you hand that image to Kubernetes and say "run this." Different jobs, different tools.

A **cluster** is a team of computers (called **nodes**) working together as a single system, coordinated by Kubernetes. You don't deploy to "a server" anymore — you deploy to the cluster, and Kubernetes figures out the details.

**kind** (Kubernetes IN Docker) is like a flight simulator for Kubernetes. It creates a real, fully functional Kubernetes cluster right on your laptop by running cluster nodes as Docker containers. It's perfect for learning and testing because you get the real Kubernetes experience without needing actual servers or a cloud account.

**kubectl** (pronounced "kube-control" or "kube-C-T-L" — people say it both ways) is your radio to talk to the air traffic controller. It's the command-line tool you'll use to send instructions to your cluster: "run this app," "show me what's running," "scale this up."

Here's a quick summary of how the pieces fit together: **Docker builds** your container image, **kind creates** a local cluster for practice, **Kubernetes runs** your containers across that cluster, and **kubectl** is how you communicate with it all.

![kind and Kubernetes: two diagrams showing the local cluster and its startup flow](../images/00-kind-and-kubernetes.svg)

## Hands-on lab

After following the [install guide](../INSTALL.md), you should already have a cluster running from the root README setup. Let's verify everything is working.

1. **Check that your kind cluster exists.** This lists all kind clusters on your machine.

```bash
kind get clusters
```

**You should see:** `beginner-lab` in the output. If you see "No kind clusters found," go back to the root README and run the setup steps.

2. **Confirm kubectl is pointed at the right cluster.** Kubernetes lets you manage multiple clusters, so kubectl uses "contexts" to know which one you're talking to.

```bash
kubectl config current-context
```

**You should see:** `kind-beginner-lab`. This means kubectl is wired up to your practice cluster. If you see a different context, your commands would go to the wrong cluster — that matters a lot in real life!

3. **See the nodes in your cluster.** A node is a machine (or in kind's case, a Docker container pretending to be a machine) that runs your workloads.

```bash
kubectl get nodes
```

**You should see:** One node with a `STATUS` of `Ready`. That means the node is healthy and can accept work. If it says `NotReady`, give it a minute — the cluster might still be starting up.

## Test yourself

1. Why is it valuable that containers run the same everywhere — what problem does that solve?
2. Does Kubernetes build your application image? Why or why not?
3. If kind runs Kubernetes inside Docker containers, is it "real" Kubernetes or a simulation?
4. What's the relationship between kubectl and the Kubernetes cluster?

<details>
<summary>See answers</summary>

1. It eliminates "works on my machine" problems. The same container runs identically on a developer's laptop, a test server, and production — no surprises from different OS versions, missing libraries, or config differences.
2. No. Kubernetes only runs and manages containers. You build your container image separately (using Docker or another build tool), then hand it to Kubernetes. Different tools, different jobs.
3. It's real Kubernetes! kind runs the actual Kubernetes software — the same code that runs in production clusters. The only difference is that the "machines" are Docker containers instead of physical servers or cloud VMs. That's what makes it great for learning.
4. kubectl is the command-line client that sends requests to the Kubernetes API. It's your way of communicating with the cluster — like a remote control or a radio to the control tower.

</details>

## What's next

Now that you know what Kubernetes is and have a running cluster, let's pop the hood and see how a cluster actually works on the inside.
