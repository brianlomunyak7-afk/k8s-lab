# Lesson 04 — Configuration and Health

> Your app is running. Now how does it know what settings to use, and how does Kubernetes know if it's healthy?

## Why does this exist?

Hard-coding a database hostname into your container image means rebuilding the whole image just to change one setting. And once your app is running, Kubernetes has no idea if it's actually healthy or stuck in an infinite loop. ConfigMaps and Secrets separate config from code. Probes let Kubernetes check on your app and react.

## How it works

A **ConfigMap** is a recipe card pinned to the fridge — your app reads it at runtime, and you swap it without rebuilding the image. It holds non-sensitive key-value pairs or whole files. Two ways to hand config to your app: as an environment variable (passing a note) or as a mounted file (sliding a document under the door).

A **Secret** is the same idea, kept in a locked drawer for passwords and API keys. **Heads up:** base64 is encoding, NOT encryption — anyone can decode it. Never commit real credentials to a repo. Use a secrets manager in production.

**Heads up:** If you mount a ConfigMap with `subPath`, it won't auto-update — you need to restart the Pod.

### Health probes

Kubernetes checks on your app with three probes:

- **Readiness probe** — the "open" sign on a shop. Until it passes, no traffic arrives. Keeps users from hitting an app that's still warming up.
- **Liveness probe** — a heartbeat monitor. If it fails repeatedly, Kubernetes restarts the container. Catches deadlocks and infinite loops.
- **Startup probe** — a grace period for slow starters. Prevents liveness from killing a container that just needs more boot time.

![Configuration sources and how probes affect traffic and restarts](../images/04-config-and-health.svg)

## Hands-on lab

1. Edit `manifests/configmap.yaml` — change the text inside the `<h1>` tags to anything you like.

2. Apply it and restart the Deployment:

```bash
kubectl apply -f manifests/configmap.yaml
kubectl rollout restart deployment/web -n k8s-lab
kubectl rollout status deployment/web -n k8s-lab
```

**You should see:** `deployment "web" successfully rolled out`.

3. Verify the change inside the container:

```bash
kubectl exec deployment/web -n k8s-lab -- cat /usr/share/nginx/html/index.html
```

4. Check the probe config:

```bash
kubectl describe deployment/web -n k8s-lab | grep -A 3 -i probe
```

## Test yourself

1. What's the difference between a ConfigMap and a Secret?
2. If a readiness probe fails, does Kubernetes restart the container?
3. Your app takes 60 seconds to start. Without a startup probe, what might happen?
4. You update a ConfigMap but the Pod still shows the old value. What's going on?

<details>
<summary>See answers</summary>

1. ConfigMap holds non-sensitive config. Secret holds sensitive values, base64-encoded — but that's encoding, not encryption.
2. No. Readiness removes the Pod from traffic. Liveness triggers restarts.
3. The liveness probe kills the container before it finishes booting, creating an endless restart loop.
4. Likely mounted with `subPath`, which doesn't auto-update. Restart the Pod.

</details>

## What's next

Your app is configured and healthy. Now you need a stable way to reach it — Services and networking in lesson 05.
