# Capstone Lab — Ship, Break, and Recover the Stack

> Ready to test everything without training wheels? Deploy the full `k8s-lab` stack, verify every layer, then diagnose and recover three realistic production incidents.

## Mission overview

In this timed-style challenge (~20 minutes), you will:
1. **Deploy** the full stack (`Namespace`, `ConfigMap`, `Secret`, `Deployment`, `Service`, `PVC`, and `RBAC`).
2. **Verify** networking, storage persistence, and least-privilege RBAC.
3. **Break & Recover** three simulated incidents using only `kubectl` diagnostic commands.

---

## Part 1: Deploy and verify the full stack

From the repository root:

```bash
kubectl apply -f manifests/namespace.yaml
kubectl apply -f manifests/configmap.yaml
kubectl apply -f manifests/secret.yaml
kubectl apply -f manifests/deployment.yaml
kubectl apply -f manifests/service.yaml
kubectl apply -f manifests/pvc.yaml
kubectl apply -f manifests/rbac.yaml
```

Verify everything is healthy:

```bash
kubectl rollout status deployment/web -n k8s-lab
kubectl get all,pvc,sa,role,rolebinding -n k8s-lab
```

Check internal DNS + HTTP end-to-end:

```bash
kubectl run capstone-curl --rm -it --restart=Never --image=busybox:stable -n k8s-lab -- wget -qO- http://web
```

---

## Part 2: Break-fix incidents

Run each setup snippet to inject a real-world failure, then diagnose and fix it before peeking at the solution!

### Incident 1: The broken release (`ImagePullBackOff`)

```bash
kubectl set image deployment/web web=nginx:typo-tag -n k8s-lab
```

**Your goal:** Find out why the new Pod isn't starting and restore the deployment with zero downtime.

<details>
<summary>See diagnosis &amp; fix</summary>

1. Check status: `kubectl get pods -n k8s-lab` (new Pod shows `ErrImagePull` / `ImagePullBackOff`, while old Pods remain `Running`).
2. Check events: `kubectl describe pods -l app=web -n k8s-lab | tail -n 15` (shows failed pull for `nginx:typo-tag`).
3. Roll back:
   ```bash
   kubectl rollout undo deployment/web -n k8s-lab
   kubectl rollout status deployment/web -n k8s-lab
   ```

</details>

### Incident 2: The silent blackhole (Service has no backends)

```bash
kubectl patch service web -n k8s-lab --type='json' -p='[{"op": "replace", "path": "/spec/selector/app", "value": "web-v2"}]'
```

**Your goal:** The Pods are `Running` and `1/1` Ready, yet `wget -qO- http://web` times out or refuses connections. Find the mismatch and fix it!

<details>
<summary>See diagnosis &amp; fix</summary>

1. Inspect EndpointSlices: `kubectl get endpointslices -l kubernetes.io/service-name=web -n k8s-lab` — `ENDPOINTS` is `<none>`!
2. Compare `kubectl describe service web -n k8s-lab` (`Selector: app=web-v2`) against `kubectl get pods --show-labels -n k8s-lab` (`app=web`).
3. Re-apply the authoritative manifest:
   ```bash
   kubectl apply -f manifests/service.yaml
   kubectl get endpointslices -l kubernetes.io/service-name=web -n k8s-lab
   ```

</details>

### Incident 3: The over-privileged vs. least-privilege check

**Your goal:** Confirm that `pod-reader` can list Pods in `k8s-lab`, CANNOT delete Pods, and CANNOT read `demo-secret`. Then verify what the `default` ServiceAccount can do.

<details>
<summary>See verification commands</summary>

```bash
kubectl auth can-i list pods -n k8s-lab --as=system:serviceaccount:k8s-lab:pod-reader      # yes
kubectl auth can-i delete pods -n k8s-lab --as=system:serviceaccount:k8s-lab:pod-reader    # no
kubectl auth can-i get secrets -n k8s-lab --as=system:serviceaccount:k8s-lab:pod-reader    # no
kubectl auth can-i list pods -n k8s-lab --as=system:serviceaccount:k8s-lab:default         # no
```

</details>

---

## Clean up

```bash
kubectl delete namespace k8s-lab
```
