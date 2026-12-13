# Lesson 05 — Networking and Services

> Pods are mortal and their IP addresses change every time they restart. A Service gives them a permanent phone number.

## Why does this exist?

In Kubernetes, Pods are created and destroyed constantly. If your frontend hardcoded a backend Pod's IP address, it would break on the very next deployment or crash. A **Service** provides a stable virtual IP and DNS name that automatically routes traffic to healthy matching Pods.

## How it works

### How Services find Pods

A Service uses a **label selector** (e.g., `app: web`). Any Pod with matching labels *and* a passing Readiness probe is automatically added to the Service's **EndpointSlices** (and legacy **Endpoints**).

### Service Types

- **ClusterIP (default):** Internal-only virtual IP. Reachable only from inside the cluster.
- **NodePort:** Opens a static port (30000–32767) on every node's IP, forwarding to the Service.
- **LoadBalancer:** Provisions an external cloud load balancer (AWS ELB, GCP LB, etc.).

### Built-in DNS

Every cluster runs **CoreDNS**. Any Pod in the cluster can reach a Service by name:
- Same namespace: `http://web`
- Cross-namespace: `http://web.k8s-lab.svc.cluster.local`

![Networking and Services: company phone system analogy and Kubernetes Services](../images/05-networking.svg)

> [!NOTE]
> **Under the hood:** A `ClusterIP` isn't a real network interface on any machine — it's a virtual IP implemented by **kube-proxy** using `iptables` or `IPVS` rules on every node. When a Pod sends a packet to the Service IP, the Linux kernel rewrites the destination to one of the healthy backend Pod IPs.

## Hands-on lab

1. **Apply the Service manifest and inspect its EndpointSlices.**
   ```bash
   kubectl apply -f manifests/service.yaml
   kubectl get svc,endpointslices -n k8s-lab
   ```
   Notice how the `EndpointSlice` lists the IP addresses of your running `web` Pods.

2. **Test the Service locally with `port-forward`.**
   ```bash
   kubectl port-forward service/web 8080:80 -n k8s-lab
   ```
   Open `http://localhost:8080` in your browser (or `curl http://localhost:8080` in another terminal), then press `Ctrl+C` to stop.

3. **Test DNS resolution and HTTP traffic from inside the cluster.**
   ```bash
   kubectl run net-test --rm -it --restart=Never --image=busybox:stable -n k8s-lab -- sh -c "nslookup web && wget -qO- http://web"
   ```
   You'll see CoreDNS resolve `web.k8s-lab.svc.cluster.local` and fetch the HTML page from your ConfigMap!

> [!TIP]
> **Pro tip:** For HTTP/HTTPS routing with hostnames and paths (like `api.example.com/v1`), production clusters use an **Ingress** (or the newer **Gateway API**) in front of `ClusterIP` Services.

## Test yourself

1. Why shouldn't you connect directly to a Pod's IP address?
2. How does a Service know which Pods to send traffic to?
3. What is the difference between `ClusterIP`, `NodePort`, and `LoadBalancer`?
4. What happens to a Pod in a Service's EndpointSlices if its Readiness probe fails?

<details>
<summary>See answers</summary>

1. Pod IPs are ephemeral and change whenever a Pod is recreated or rescheduled.
2. Using **label selectors** (matching `spec.selector` on the Service to `metadata.labels` on the Pods).
3. `ClusterIP` is internal-only; `NodePort` exposes a port on every node; `LoadBalancer` provisions an external cloud load balancer.
4. It is temporarily removed from the Service's EndpointSlices so it receives no traffic until it becomes ready again.

</details>

## What's next

You can now deploy, configure, and expose stateless apps. Next, let's see how Kubernetes handles **storage and stateful apps**.
