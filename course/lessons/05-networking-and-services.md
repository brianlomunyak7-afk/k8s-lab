# Lesson 05 — Networking and Services

> Pods come and go, but your users need a phone number that never changes.

## Why does this exist?

Here's the problem: you've got 3 copies of your app running across different nodes. Each pod has its own IP address, but those IPs change every time a pod restarts. If your frontend hard-codes a backend pod's IP, it breaks the moment that pod gets replaced. You need a stable address that always reaches a healthy backend — no matter how many pods come and go behind the scenes. That's exactly what a Service provides: one stable address, always pointing to the right pods.

## How it works

Think of it this way: a **Service** is a company's main phone number. Employees (Pods) come and go — they get hired, they quit, they transfer departments — but the phone number on the website never changes. Callers do not need to know which employee picks up. They dial the number, and someone answers. In Kubernetes, that is exactly what a Service does. It gives you a stable IP address and DNS name that always routes to healthy Pods, no matter how many times those Pods are replaced.

**Why not connect to a Pod IP directly?** Pods are like temp workers — they come and go, and each one gets a new phone number (IP address). If you hard-code a Pod's IP, your connection breaks the moment that Pod restarts. The Service gives you a stable number that always reaches someone.

A **Service** selects its target Pods using labels. Any Pod with a matching label automatically becomes a backend. When a Pod is created or destroyed, Kubernetes updates an **Endpoints** list — think of it as the company's internal phone directory, auto-updated whenever employees join or leave.

Two important port settings: **`port`** is the number callers dial (the Service port), and **`targetPort`** is the extension that rings on the actual Pod (the container port). They can be different.

### Service types

Kubernetes offers different types of Services depending on who needs to reach your app:

- **ClusterIP** (the default) — an internal extension. Only reachable from inside the cluster. Perfect for backend services that other Pods need to talk to but the outside world should not.
- **NodePort** — a direct outside line. It opens a specific port on every node in the cluster. Anyone who can reach a node can reach your app. Useful for development but clunky for production.
- **LoadBalancer** — a receptionist who answers the main line and routes calls to whoever is available. This provisions a real external load balancer (in cloud environments) and is the standard way to expose apps to the internet.

**In plain English:** ClusterIP = internal only. NodePort = open a port on every machine. LoadBalancer = get a real public endpoint.

**Heads up:** in a local cluster like kind, there is no cloud provider to create a LoadBalancer. You will typically use NodePort or port-forwarding for local development.

**Port-forward** is a temporary debugging trick — like plugging in a patch cable directly from your laptop to a single Pod or Service. It is great for quick tests but is not how you expose things in production.

![Service routing, stable DNS name, and Pod backends](../images/05-networking.svg)

## Hands-on lab

1. Create the Service for your web Deployment:

```bash
kubectl apply -f manifests/service.yaml
```

2. Check the Service and its endpoints:

```bash
kubectl get service,endpointslices -n k8s-lab
```

**You should see:** a Service named `web` with a ClusterIP address, and an EndpointSlice listing the IPs of the Pods backing it. Those endpoint IPs should match your running Pod IPs.

3. Verify the endpoint IPs match your Pods:

```bash
kubectl get pods -n k8s-lab -o wide
```

**Notice:** the Pod IPs in the `IP` column should match the addresses listed in the EndpointSlice. This is the internal phone directory in action.

4. Set up a port-forward so you can reach the Service from your machine:

```bash
kubectl port-forward service/web 8080:80 -n k8s-lab
```

This creates a temporary tunnel: traffic to `localhost:8080` on your machine gets forwarded to port `80` on the Service, which routes it to one of your Pods.

5. In another terminal, test the connection:

```bash
curl http://localhost:8080
```

**You should see:** the HTML page from your ConfigMap. You just reached a Pod through the Service, without knowing or caring which Pod answered.

6. Go back to the first terminal and stop the port-forward with Ctrl+C. The tunnel is gone — `localhost:8080` will stop responding. That is why port-forward is for debugging, not production.

7. Look at the Service's DNS name:

```bash
kubectl run tmp-curl --image=curlimages/curl --rm -i --restart=Never -n k8s-lab -- curl -s http://web.k8s-lab.svc.cluster.local
```

**You should see:** the same HTML page. Inside the cluster, every Service gets a DNS name in the format `<service>.<namespace>.svc.cluster.local`. Pods can use this name instead of hard-coding IPs.

## Test yourself

1. What problem does a Service solve that a Pod IP does not?
2. What is the difference between `port` and `targetPort` on a Service?
3. You have a Service but `curl` returns "connection refused." What is the first thing you would check?
4. When would you choose ClusterIP over NodePort?

<details>
<summary>See answers</summary>

1. Pod IPs change every time a Pod restarts. A Service provides a stable IP and DNS name that always routes to healthy, matching Pods.
2. `port` is what callers connect to (the Service port). `targetPort` is the port the traffic gets forwarded to on the actual container.
3. Check the EndpointSlice — if it is empty, no Pods match the Service's label selector. The Service has nowhere to send traffic.
4. ClusterIP is the right choice when only other Pods inside the cluster need to reach the Service (like a backend API). NodePort is for when something outside the cluster needs access.

</details>

## What's next

You can reach your Pods through a stable Service. Next, you will learn how to manage storage so your data survives Pod restarts.
