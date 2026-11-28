# 02 | kubectl, YAML, and desired state

**Goal:** Apply a manifest and inspect the resource Kubernetes creates.

## Notes

- A YAML **manifest** declares a resource. `apiVersion` and `kind` identify its
  type; `metadata` names it; `spec` describes the desired state.
- `kubectl apply -f FILE` applies a manifest; `get` summarizes; `describe`
  shows details and recent events.
- **Labels** tag resources. **Selectors** let Services and controllers find
  matching Pods.
- `-n k8s-lab` selects this course's namespace.

![Applying a manifest and comparing desired with actual state](../images/02-kubectl-and-state.svg)

## Try it

Run these from the project root:

```bash
kubectl apply -f manifests/namespace.yaml
kubectl apply -f manifests/pod.yaml
kubectl get pods -n k8s-lab
kubectl describe pod hello-pod -n k8s-lab
kubectl explain pod.spec.containers
kubectl delete -f manifests/pod.yaml
```

**Check:** Which command shows events? **`kubectl describe`.** What does
`spec` describe? **The resource's desired configuration.**
