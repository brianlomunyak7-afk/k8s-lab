# Lesson 05 — Networking and Services

> Pods come and go, but your users need a phone number that never changes.

## Why does this exist?

You've got 3 copies of your app running. Each pod has its own IP, but those IPs change every time a pod restarts. Hard-code a pod's IP and it breaks the moment that pod gets replaced. You need one stable address that always reaches a healthy backend. That's what a Service does.

## How it works

A **Service** is like a company's phone number — employees (Pods) come and go, but the number never changes. Callers don't need to know who picks up. The Service selects pods by label, and Kubernetes auto-updates an **Endpoints** list whenever pods join or leave.

Two port settings: **`port`** is what callers dial (Service port), **`targetPort`** is where it rings on the Pod. Example: `port: 80` and `targetPort: 8080` means callers dial 80, the call rings on 8080.

### Service types

- **ClusterIP** (default) — internal only. Other pods can reach it, the outside world can't.
- **NodePort** — opens a port on every node. Useful for dev, clunky for production.
- **LoadBalancer** — provisions a real external load balancer (cloud environments). The standard way to expose apps publicly.

**Heads up:** kind has no cloud provider, so LoadBalancer won't work locally. Use port-forward for testing.

**Port-forward** is a temporary patch cable from your laptop to a Pod or Service — great for debugging, not for production.

![Service routing, stable DNS name, and Pod backends](../images/05-networking.svg)

## Hands-on lab

1. Create the Service:

```bash
kubectl apply -f manifests/service.yaml
```

2. Check the Service and its endpoints:

```bash
kubectl get service,endpointslices -n k8s-lab
```

3. Verify endpoint IPs match your Pods:

```bash
kubectl get pods -n k8s-lab -o wide
```

4. Port-forward to reach the Service from your machine:

```bash
kubectl port-forward service/web 8080:80 -n k8s-lab
```

5. In another terminal (Ctrl+Shift+T for a new tab), test it:

```bash
curl http://localhost:8080
```

**You should see:** the HTML page from your ConfigMap.

6. Stop the port-forward with Ctrl+C, then test in-cluster DNS:

```bash
kubectl run tmp-curl --image=curlimages/curl --rm -i --restart=Never -n k8s-lab -- curl -s http://web.k8s-lab.svc.cluster.local
```

**You should see:** the same page. Every Service gets a DNS name: `<service>.<namespace>.svc.cluster.local`.

## Test yourself

1. What problem does a Service solve that a Pod IP doesn't?
2. What's the difference between `port` and `targetPort`?
3. You have a Service but `curl` returns "connection refused." First thing to check?
4. When would you choose ClusterIP over NodePort?

<details>
<summary>See answers</summary>

1. Pod IPs change on restart. A Service gives a stable IP and DNS name that always routes to healthy pods.
2. `port` is what callers connect to. `targetPort` is where traffic lands on the container.
3. Check the EndpointSlice — if empty, no pods match the label selector.
4. ClusterIP when only other pods need to reach the service. NodePort when something outside the cluster needs access.

</details>

## What's next

You can reach your Pods through a stable Service. Next: how to manage storage so data survives restarts.
