# 04 | Configuration and health

**Goal:** Supply app configuration and understand the three common probes.

## Notes

- A **ConfigMap** stores non-secret settings; a **Secret** is for sensitive
  values. Base64 is encoding, not encryption. Never commit real credentials.
- **Startup** gives a slow app time to initialize. **Readiness** controls
  whether it gets Service traffic. **Liveness** can restart a stuck container.
- A ConfigMap mounted with `subPath` needs a Pod restart before file changes
  appear.

![Configuration sources and how probes affect traffic and restarts](../images/04-config-and-health.svg)

## Try it

Change the page heading in `manifests/configmap.yaml`, then apply and restart:

```bash
kubectl apply -f manifests/configmap.yaml
kubectl rollout restart deployment/web -n k8s-lab
kubectl rollout status deployment/web -n k8s-lab
kubectl exec deployment/web -n k8s-lab -- cat /usr/share/nginx/html/index.html
```

**Check:** Which probe controls traffic? **Readiness.** Which one can restart a
stuck container? **Liveness.**
