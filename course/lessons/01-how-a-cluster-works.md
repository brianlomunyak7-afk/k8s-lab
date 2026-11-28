# Lesson 01 — How a Cluster Works

> A Kubernetes cluster is like a well-run company — different roles, clear responsibilities, and a system that keeps things running even when surprises happen.

## Why does this exist?

Why not just run Kubernetes as one big program on one machine? Because that's a single point of failure — if that machine dies, everything dies. A cluster splits the work into two roles: a brain (the control plane) that makes decisions, and workers (nodes) that run your apps. If a worker crashes, the brain notices and moves the work elsewhere. This separation is what makes Kubernetes resilient — the management layer and the work layer can fail independently without taking each other down.

## How it works

Imagine a company with a management floor and several working floors. The management team doesn't assemble products themselves — they plan, coordinate, and make sure every department is doing what it should. If someone calls in sick, management reassigns the work. If demand goes up, they hire more people. The working floors are where the real output happens, but nothing runs smoothly without the management team making decisions. In Kubernetes, that's exactly how a cluster works — there's a **control plane** (the management team) and **worker nodes** (the working floors). The control plane makes all the decisions; the nodes do the actual work of running your applications.

A **cluster** is the entire operation — control plane plus worker nodes, working together as one system. Let's meet each team member.

### The control plane (management team)

The **API server** is the company's reception desk and front door. Every single request — whether it comes from you typing kubectl commands, from internal components, or from automated systems — goes through the API server first. Nothing happens in the cluster without the API server knowing about it.

**In plain English:** The API server is the only way in. Everything talks to it, and it talks to everything.

**etcd** (pronounced "et-see-dee") is the company's master filing cabinet. It stores every piece of information about the cluster: what should be running, what is running, configurations, secrets — everything. It's the single source of truth. If etcd says there should be 3 copies of your app, then 3 copies is the goal, period.

**In plain English:** etcd remembers everything. If the cluster forgets what it's supposed to look like, etcd has the answer.

The **scheduler** is like HR placing new hires. When a new workload needs to run, the scheduler looks at all available nodes and picks the best fit: "Node B has enough memory, the right capabilities, and isn't overloaded — send the new work there." It considers resource requirements, constraints, and balance across the cluster.

**In plain English:** The scheduler decides where things run. You say "run this," the scheduler says "put it on that node."

**Controllers** are the obsessive managers of the Kubernetes world. Each controller has one job: compare the plan with reality and fix any gaps. Is the plan to have 3 copies of your app running but only 2 exist? A controller notices and creates the missing one. Did a copy crash? A controller sees that and spins up a replacement. They never stop checking.

**In plain English:** Controllers are the fix-it crew. They constantly ask: "Does reality match the plan? No? Let me fix it."

### The reconciliation loop

This is **the** core idea of Kubernetes, so let's make sure it sticks:

1. **Check the plan** — read the desired state from etcd
2. **Check reality** — observe what's actually running
3. **Fix the gap** — take action to make reality match the plan
4. **Repeat forever**

This is called the **reconciliation loop**, and it runs continuously. You never tell Kubernetes "start container #3 on node B at 2:15 PM." Instead, you say "I want 3 copies running" and the reconciliation loop makes it happen — and keeps it that way.

**Heads up:** This "desired state vs. actual state" thinking is different from traditional operations where you run commands step by step. In Kubernetes, you describe the end goal and trust the system to get there. This can feel strange at first, but it's incredibly powerful.

### Worker nodes (the working floors)

Each **node** is a machine (physical or virtual) where your applications actually run. Every node has a **kubelet** — think of it as the team lead on each floor. The kubelet takes instructions from the control plane ("you need to run these containers") and makes sure they're actually running. If a container dies on its node, the kubelet knows about it.

The kubelet works with a **container runtime** (like containerd or Docker) to actually start and stop containers. The kubelet gives the orders; the runtime does the hands-on work.

**In plain English:** Nodes are where your apps live. Each node has a kubelet (team lead) that takes orders from management and gets things done.

![Cluster architecture and the path from desired state to a running Pod](../images/01-cluster-architecture.svg)

### Putting it all together: what happens when you deploy an app

Here's the full flow when you tell Kubernetes to run something:

1. You send a request through **kubectl** (which talks to the **API server**)
2. The API server validates the request and stores the desired state in **etcd**
3. A **controller** notices the new desired state and realizes something needs to happen
4. The **scheduler** picks the best node for the work
5. The **kubelet** on that node gets the assignment and tells the container runtime to start the container
6. The **reconciliation loop** continues monitoring — if anything drifts from the plan, the cycle corrects it

## Hands-on lab

Let's peek inside your cluster and see these components in action.

1. **Check out your cluster's nodes.** The `-o wide` flag gives you extra details like the OS and container runtime.

```bash
kubectl get nodes -o wide
```

**You should see:** One node (since kind gives you a single-node cluster by default). Notice the `STATUS` column — it should say `Ready`. The `CONTAINER-RUNTIME` column shows what's actually running containers under the hood.

2. **Look at the system components that make up the control plane.** Kubernetes runs its own infrastructure as containers in a special namespace called `kube-system`.

```bash
kubectl get pods -n kube-system
```

**You should see:** Several pods with names like `etcd-*`, `kube-apiserver-*`, `kube-scheduler-*`, and `kube-controller-manager-*`. These are the components we just talked about — the API server, etcd, the scheduler, and the controllers — all running as pods inside the cluster. You'll also see `coredns` (handles DNS inside the cluster) and `kindnet` (handles networking). Don't worry about those for now.

**Notice:** Even the management team runs as containers! Kubernetes manages itself using the same mechanisms it uses to manage your apps. That's a pretty elegant design.

3. **See where the API server lives.** This confirms the front door address.

```bash
kubectl cluster-info
```

**You should see:** The Kubernetes control plane address (something like `https://127.0.0.1:PORT`). This is the reception desk address — every kubectl command you run sends its request here.

## Test yourself

1. What's the difference between the control plane and worker nodes?
2. You tell Kubernetes you want 5 copies of your app. One crashes. What happens, and which components are involved?
3. Why does every request go through the API server instead of components talking directly to each other?
4. What is the reconciliation loop, and why is it considered the core idea of Kubernetes?

<details>
<summary>See answers</summary>

1. The control plane is the management team — it makes decisions about what should run and where (API server, etcd, scheduler, controllers). Worker nodes are where the actual application containers run, each managed by a kubelet. The control plane coordinates; nodes execute.
2. The reconciliation loop catches it. A controller compares the desired state (5 copies) with reality (now 4 copies), detects the gap, and decides a new copy is needed. The scheduler picks a node for the replacement. The kubelet on that node starts the new container. All of this happens automatically — you don't have to do anything.
3. The API server acts as the single point of coordination. This keeps things secure (one place to authenticate and authorize), consistent (one place to validate requests), and simple to reason about. It also means etcd — the source of truth — is only accessed through one controlled gateway.
4. The reconciliation loop is the continuous cycle of: check the desired state, check actual state, fix any differences, repeat. It's the core idea because it means Kubernetes is self-healing — you describe what you want, and the system continuously works to make reality match your description, without you needing to give step-by-step instructions.

</details>

## What's next

You've seen how the cluster is organized. Next, you'll learn how to actually talk to it — using kubectl commands and YAML files to tell Kubernetes what you want.
