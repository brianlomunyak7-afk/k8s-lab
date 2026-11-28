# 07 | Scheduling and scaling

**Goal:** Tell where Pods run from how many Pods an app needs.

## Notes

- The **scheduler** places a Pod on a node that satisfies its resource
  requests and scheduling rules.
- **Requests** guide placement. **Limits** cap container usage; memory-limit
  failures can terminate a container.
- An **HPA** adjusts replica count from metrics. It does not add nodes, and
  metrics support may not be installed in kind.
- Taints/tolerations and node affinity add placement rules.

![Scheduler placement and the HPA replica-count loop](../images/07-scheduling-and-scaling.svg)

## Try it

```bash
kubectl get pods -n k8s-lab -o wide
kubectl describe pod -n k8s-lab -l app=web
kubectl top nodes
```

If `kubectl top` says Metrics API is unavailable, that is expected on many kind
clusters; it does not mean the app is broken.

**Check:** Who decides how many Pods? **HPA / workload target.** Who decides
which node? **Scheduler.**
