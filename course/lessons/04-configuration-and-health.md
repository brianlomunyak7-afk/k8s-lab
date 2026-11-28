# Lesson 04 — Configuration and Health

> Your app is running. Now how does it know what settings to use, and how does Kubernetes know if it is healthy?

## Why does this exist?

Imagine you hard-code your database hostname into your app's container image. Now you need to point it at a different database for testing — do you rebuild the entire image just to change one line? That's slow and wasteful. And once your app is running, how does Kubernetes know if it's actually healthy and serving users, versus stuck in an infinite loop pretending to be alive? ConfigMaps and Secrets solve the first problem — they let you inject settings without rebuilding. Probes solve the second — they give Kubernetes a way to check on your app's health and take action when something's wrong.

## How it works

Think of it this way: a **ConfigMap** is a recipe card pinned to the fridge. Your app reads it at runtime, and you can swap it out without rewriting the entire cookbook (rebuilding the container image). A **Secret** is the same idea, but kept in a locked drawer for sensitive stuff like passwords and API keys. In Kubernetes, these two objects let you separate your configuration from your code — so the same container image can behave differently depending on what config you hand it.

A **ConfigMap** holds non-sensitive key-value pairs or entire files. You can inject them into a Pod as environment variables or mount them as files. This is perfect for things like feature flags, page content, or database hostnames.

A **Secret** works almost identically, but the values are base64-encoded. **Heads up:** base64 is encoding, NOT encryption. It is like writing a secret in pig latin — anyone can decode it. Never commit real credentials to a repository, even inside a Secret manifest. In production, use a secrets manager or enable encryption at rest.

**In plain English:** ConfigMaps and Secrets keep your settings outside the container so you can change them without rebuilding anything.

**Heads up:** if you mount a ConfigMap using `subPath`, the file will not auto-update when you change the ConfigMap. You will need to restart the Pod to pick up the changes.

### Health probes

Kubernetes does not just launch your app and hope for the best. It actively checks on it using three types of probes:

A **readiness probe** is the "open" sign on a shop door. It answers the question: "Am I ready to serve customers?" Until this probe passes, Kubernetes will not send any traffic to the Pod. If your app needs a few seconds to warm up a cache or connect to a database, the readiness probe keeps users from hitting it too early.

A **liveness probe** is a heartbeat monitor. It answers: "Am I still alive?" If this fails repeatedly, Kubernetes restarts the container. This catches situations where your app is running but stuck in a deadlock or infinite loop.

A **startup probe** is a grace period for slow starters. It says: "Still booting up? Take your time, I will not check liveness until you are done." Without this, a liveness probe might kill a container that just needs longer to start — think large Java apps loading huge models.

**In plain English:** Readiness controls traffic. Liveness triggers restarts. Startup buys time for slow boots.

![Configuration sources and how probes affect traffic and restarts](../images/04-config-and-health.svg)

## Hands-on lab

You are going to change your app's configuration and watch Kubernetes pick up the change.

1. Open `manifests/configmap.yaml` and change the page heading to something different (any text you like).

2. Apply the updated ConfigMap:

```bash
kubectl apply -f manifests/configmap.yaml
```

**Notice:** the ConfigMap is updated in Kubernetes, but your running Pods still have the old version mounted.

3. Restart the Deployment to pick up the new config:

```bash
kubectl rollout restart deployment/web -n k8s-lab
```

4. Wait for the rollout to complete:

```bash
kubectl rollout status deployment/web -n k8s-lab
```

**You should see:** `deployment "web" successfully rolled out`. Kubernetes gracefully replaced the old Pods with new ones that mount the updated ConfigMap.

5. Verify the change took effect by reading the file inside the container:

```bash
kubectl exec deployment/web -n k8s-lab -- cat /usr/share/nginx/html/index.html
```

**You should see:** your updated heading in the HTML output. This confirms the new ConfigMap content was mounted into the fresh Pods.

6. Check the probe configuration on your Deployment:

```bash
kubectl describe deployment/web -n k8s-lab | grep -A 3 -i probe
```

**Notice:** if probes are configured, you will see their type (httpGet, exec, or tcpSocket), the path they check, and how often they run.

## Test yourself

1. What is the difference between a ConfigMap and a Secret?
2. If a readiness probe fails, does Kubernetes restart the container?
3. Your app takes 60 seconds to start. Without a startup probe, what might happen?
4. You update a ConfigMap but your Pod still shows the old value. What could be going on?

<details>
<summary>See answers</summary>

1. A ConfigMap holds non-sensitive config. A Secret holds sensitive values and base64-encodes them — but base64 is NOT encryption, so Secrets are only slightly more protected by default.
2. No. A failing readiness probe removes the Pod from Service traffic, but it does not restart anything. The liveness probe is the one that triggers restarts.
3. The liveness probe might start checking before the app is ready, see failures, and restart the container — creating an endless restart loop. A startup probe prevents this.
4. If the ConfigMap is mounted with `subPath`, changes do not propagate automatically. You need to restart the Pod (or the Deployment) to pick up the new content.

</details>

## What's next

Your app is configured and healthy. Now you need a stable way to reach it — that is where Services and networking come in, covered in lesson 05.
