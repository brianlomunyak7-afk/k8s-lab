# Lesson 04 — Configuration and Health Checks

> Never bake environment-specific settings or passwords into container images. Separate config from code, and tell Kubernetes how to tell when your app is actually healthy.

## Why does this exist?

If you hardcode database URLs or API keys into your image, you have to rebuild the image for every environment (dev, staging, prod) — and anyone with image access can read your secrets. Meanwhile, a container process being "running" doesn't mean the app inside is ready to serve traffic.

## How it works

### ConfigMaps and Secrets

- **ConfigMap:** Stores non-sensitive key-value configuration (feature flags, config files, URLs). Mounted as environment variables or files inside the Pod.
- **Secret:** Stores sensitive data (passwords, tokens, TLS certs).

> [!WARNING]
> **Security gotcha:** By default, Kubernetes Secrets are only **base64-encoded**, NOT encrypted! Anyone with `kubectl get secret` permissions can decode them. In production, enable **Encryption at Rest** in `etcd` or use an external secrets manager (like Vault or AWS/GCP Secrets Manager).

### Health Probes

Kubernetes uses three probes to manage Pod lifecycle:
1. **Startup Probe:** Gives slow-starting apps grace time before liveness/readiness checks kick in.
2. **Readiness Probe:** Answers *"Can this Pod serve traffic right now?"* If it fails, the **Service** removes the Pod from load balancing (no restart).
3. **Liveness Probe:** Answers *"Is this app deadlocked or broken?"* If it fails, the **kubelet** restarts the container.

![Configuration and health checks: restaurant analogy and Kubernetes probes](../images/04-config-and-health.svg)

> [!NOTE]
> **Under the hood:** Probes are executed by the **kubelet** on the worker node (via HTTP GET, TCP socket, or `exec` command). If a container is stuck in an infinite loop, `readinessProbe` stops user traffic immediately while `livenessProbe` triggers a clean restart.

## Hands-on lab

1. **Apply the ConfigMap and Secret manifests.**
   ```bash
   kubectl apply -f manifests/configmap.yaml
   kubectl apply -f manifests/secret.yaml
   kubectl get configmaps,secrets -n k8s-lab
   ```

2. **See how `manifests/deployment.yaml` mounts `web-content` and defines probes.**
   ```bash
   kubectl describe deployment web -n k8s-lab
   ```
   Notice how the `web` container mounts `index.html` using `subPath: index.html` and configures both `Readiness` and `Liveness` HTTP GET probes on port `http` (`80`).

3. **Decode the `demo-secret` values (to see why base64 ≠ encryption).**
   ```bash
   kubectl get secret demo-secret -n k8s-lab -o jsonpath='{.data.username}' | base64 -d && echo
   kubectl get secret demo-secret -n k8s-lab -o jsonpath='{.data.password}' | base64 -d && echo
   ```

> [!TIP]
> **Pro tip:** When a ConfigMap is mounted as a directory volume, Kubernetes updates the files inside the Pod automatically after a short kubelet sync delay. However, when mounted with **`subPath`** (as in `manifests/deployment.yaml`) or as **environment variables**, the container does **not** auto-refresh — you must trigger a restart with `kubectl rollout restart deployment/web -n k8s-lab`.

## Test yourself

1. What is the difference between a ConfigMap and a Secret?
2. Is a Kubernetes Secret encrypted by default?
3. What happens when a **Readiness** probe fails vs. a **Liveness** probe?
4. Why would you add a **Startup** probe?

<details>
<summary>See answers</summary>

1. ConfigMaps store non-sensitive configuration; Secrets store sensitive data like passwords and tokens.
2. No — it is only base64-encoded by default.
3. A failing Readiness probe removes the Pod from Service endpoints (stops traffic, no restart). A failing Liveness probe causes the kubelet to restart the container.
4. To prevent the Liveness probe from killing a slow-starting application before it finishes booting.

</details>

## What's next

Your Pods are configured and healthy. Next, let's connect them to each other and to the outside world using **Services**.
