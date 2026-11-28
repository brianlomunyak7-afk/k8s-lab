# Lesson 02 — kubectl, YAML, and Desired State

> You don't tell Kubernetes how to do things. You tell it what you want, and it figures out the rest.

## Why does this exist?

Before tools like Kubernetes, deploying software meant SSHing into servers and running commands by hand: "install this package, start this process, edit this config file." The problem? Every server slowly drifts into a unique snowflake. Nobody remembers exactly what commands were run or in what order. When things break, you can't reproduce the setup. YAML manifests and desired state fix this. Instead of giving step-by-step instructions, you write a file that says "here's what I want." Kubernetes reads it and makes it real. The file goes into version control, so you always know what your cluster should look like — and you can reproduce it anytime.

## How it works

When you order food on a delivery app, you don't tell the kitchen which pan to use, what temperature to set the oven to, or which route the driver should take. You fill out an order form — "I want 3 large pizzas with these toppings, delivered to this address" — and the system handles the rest. If a driver gets stuck in traffic, the system reroutes. If the kitchen runs out of an ingredient, it figures out a substitute or tells you. In Kubernetes, that's exactly how you work. You write a **YAML manifest** (your order form), hand it to Kubernetes with kubectl (your remote control), and Kubernetes makes it happen. You declare WHAT you want, not HOW to do it. This is called **desired state**, and it's one of the most important ideas you'll learn.

### kubectl — your remote control

**kubectl** is the command-line tool you use to interact with your cluster. Think of it as a remote control — you point it at your cluster and press buttons: "show me what's running," "apply this configuration," "delete that resource."

Here are the commands you'll use most:

- **`kubectl apply -f FILE`** — submit your order. This sends a YAML file to the cluster and says "make this happen." If the resource already exists, Kubernetes updates it to match.
- **`kubectl get`** — check order status at a glance. Shows a summary table of resources (name, status, age).
- **`kubectl describe`** — ask for the full story. Shows all the details about a resource plus recent events (what happened to it and when). This is your go-to for debugging.
- **`kubectl delete`** — cancel the order. Removes a resource from the cluster.
- **`kubectl explain`** — read the menu. Shows you what fields are available for any resource type, with descriptions. Incredibly useful when you're writing YAML and can't remember the field names.

**In plain English:** `apply` creates or updates, `get` gives a quick summary, `describe` gives the full story, `delete` removes, and `explain` shows you what's possible.

Now that you know the remote control buttons, let's look at the order form you'll be sending.

### YAML manifests — your order form

A **YAML manifest** is a text file where you describe a Kubernetes resource. Every manifest has four key sections:

```yaml
apiVersion: v1          # Which version of the Kubernetes API to use
kind: Pod               # What type of resource you want
metadata:               # The name and labels for this resource
  name: hello-pod
  namespace: k8s-lab
  labels:
    app: hello
spec:                   # What you actually want — the desired state
  containers:
  - name: hello
    image: nginx:latest
```

- **`apiVersion`** and **`kind`** identify what you're creating (like choosing "pizza" from the menu)
- **`metadata`** gives it a name and optional labels (the name on your order)
- **`spec`** is the important part — it describes your desired state (the toppings, the size, the crust)

**In plain English:** A YAML manifest is a filled-out order form. You specify the type of resource, give it a name, and describe exactly what you want.

**Heads up:** YAML is whitespace-sensitive. Indentation matters, and it must be spaces, not tabs. If you get a weird error when applying a manifest, check your indentation first. This trips up almost everyone at some point.

```yaml
# Wrong — tab indentation:
	name: hello
# Right — space indentation:
  name: hello
```

So you've written the form and sent it in with `apply`. What actually happens next?

### Desired state — ordering, not cooking

Here's the mental shift that makes Kubernetes click: **you describe the end goal, not the steps to get there.**

When you run `kubectl apply`, you're saying "here's what I want the world to look like." Kubernetes compares your desired state with the current actual state, figures out what needs to change, and makes those changes. If nothing needs to change, it does nothing.

This means you can run `kubectl apply` with the same file multiple times and it's perfectly safe. The first time, it creates the resource. After that, it only changes what's different. This property is called **idempotency** — don't worry about the fancy word, just know that applying the same file twice won't break anything.

**In plain English:** You say "I want 3 pizzas." If 3 are already made, nothing happens. If only 1 exists, 2 more get made. You don't have to track what exists — Kubernetes does that.

### Labels — sticky notes for organizing things

**Labels** are key-value pairs you attach to resources, like color-coded sticky notes. For example: `app: hello`, `team: frontend`, `env: production`. They don't change how the resource works — they're just tags for organizing and finding things.

**Selectors** are how you find resources by their labels. Services, controllers, and even your kubectl commands can use selectors to target specific groups: "show me all pods with label `app: hello`" or "route traffic to pods labeled `team: frontend`."

**In plain English:** Labels are name tags. Selectors are how you search by name tag. Together they're how Kubernetes keeps track of what belongs to what.

### Namespaces — separate rooms in the same building

You'll notice `-n k8s-lab` on many commands in this course. The `-n` flag specifies a **namespace**. Namespaces are like separate rooms in the same building — resources in different namespaces don't bump into each other. This course uses the `k8s-lab` namespace to keep your practice resources separate from system resources.

**In plain English:** A namespace is a folder for your Kubernetes resources. We use `k8s-lab` so our stuff doesn't mix with system stuff.

![Applying a manifest and comparing desired with actual state](../images/02-kubectl-and-state.svg)

## Hands-on lab

Let's put this into practice. Run these commands from the project root.

1. **Create the namespace for this course.** This sets up the `k8s-lab` namespace where all your practice resources will live.

```bash
kubectl apply -f manifests/namespace.yaml
```

**You should see:** `namespace/k8s-lab created` (or `unchanged` if it already exists). This is your first `apply` — you just submitted an order form telling Kubernetes "I want a namespace called k8s-lab to exist."

2. **Deploy your first pod.** A Pod is the smallest thing Kubernetes runs — we'll cover it properly in a later lesson. For now, just know it's a wrapper around one or more containers.

```bash
kubectl apply -f manifests/pod.yaml
```

**You should see:** `pod/hello-pod created`. Kubernetes received your order and is working on it.

3. **Check the status of your pod.** This is the "quick glance" view.

```bash
kubectl get pods -n k8s-lab
```

**You should see:** A table with `hello-pod` listed. Look at the `STATUS` column — it should say `Running`. The `READY` column shows something like `1/1`, meaning 1 out of 1 containers in the pod are ready. If you see `ContainerCreating`, wait a few seconds and run it again — Kubernetes is still pulling the container image.

4. **Get the full story on your pod.** This is where you go when something isn't working or you want to understand what happened.

```bash
kubectl describe pod hello-pod -n k8s-lab
```

**Notice:** Scroll through the output. You'll see the pod's labels, which node it's running on, the container image, and — most useful — an `Events` section at the bottom. Events tell the story of your pod's life: "Scheduled on node X," "Pulling image," "Started container." When things go wrong, the Events section is your best friend for figuring out why.

5. **Explore what a Pod spec can contain.** The `explain` command is like built-in documentation.

```bash
kubectl explain pod.spec.containers
```

**You should see:** A description of the `containers` field plus all its sub-fields (name, image, ports, env, resources, and many more). This is incredibly handy when you're writing YAML and wondering "what fields can I use here?" You don't need to memorize these — just know that `kubectl explain` exists.

6. **Clean up by deleting the pod.** This removes the resource from the cluster.

```bash
kubectl delete -f manifests/pod.yaml
```

**You should see:** `pod "hello-pod" deleted`. Kubernetes removed the pod. If you run `kubectl get pods -n k8s-lab` now, it should be gone (or show `Terminating` briefly).

**Notice:** We deleted by passing the same YAML file we used to create. You can also delete by name: `kubectl delete pod hello-pod -n k8s-lab`. Both work.

## Test yourself

1. What's the difference between `kubectl get` and `kubectl describe`?
2. You run `kubectl apply -f pod.yaml` twice with the same file. What happens the second time, and why?
3. A pod is stuck in `Pending` status. Which kubectl command would you run first to investigate, and what section of the output would you look at?
4. Why do labels matter? Give an example of how they might be used in a real project.

<details>
<summary>See answers</summary>

1. `kubectl get` gives a summary table — name, status, age. It's a quick glance. `kubectl describe` gives the full story — all configuration details, plus recent events showing what happened and when. Use `get` to check status quickly; use `describe` when you need to investigate or debug.
2. Nothing changes. Kubernetes compares the desired state in the file with the current actual state, sees they match, and reports the resource as `unchanged`. This is safe by design — you can apply the same file as many times as you want.
3. Run `kubectl describe pod <name> -n <namespace>` and look at the **Events** section at the bottom. It will tell you why the pod is stuck — maybe the scheduler couldn't find a node with enough resources, or the container image couldn't be pulled.
4. Labels help you organize and select resources. For example, in a real project you might label pods with `team: frontend`, `env: staging`, and `app: web-ui`. Then a Service can use a selector like `app: web-ui` to route traffic only to those specific pods. Teams can filter dashboards by their label. Labels are the glue that connects resources to each other.

</details>

## What's next

You've learned how to talk to the cluster and define resources in YAML. Next, you'll dive deeper into Pods — the fundamental building block that actually runs your containers.
