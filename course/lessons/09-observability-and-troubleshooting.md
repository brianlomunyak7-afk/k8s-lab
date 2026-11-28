# 09 | Observability and troubleshooting

**Goal:** Find the cause of a Pod problem instead of guessing.

## Notes

- Start with `get` for status, then `describe` for details and events.
- Use `logs` for container output; `logs --previous` checks the last crashed
  container.
- Events are temporary clues. Metrics show resource use; traces follow a
  request across services.
- `Pending`, `ImagePullBackOff`, and `CrashLoopBackOff` describe states, not
  root causes.

![Observability signals and a step-by-step troubleshooting loop](../images/09-troubleshooting.svg)

## Try it

Create a Pod with a deliberately invalid image, inspect its events, then clean
it up:

```bash
kubectl run broken-demo --image=nginx-image-does-not-exist -n k8s-lab
kubectl describe pod broken-demo -n k8s-lab
kubectl get events -n k8s-lab --sort-by=.metadata.creationTimestamp
kubectl delete pod broken-demo -n k8s-lab
```

**Check:** Where do you look for the image-pull clue? **Pod events in
`describe`.** Where do you read app output? **`kubectl logs`.**
