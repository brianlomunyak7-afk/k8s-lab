# 03 | Pods and workloads

**Goal:** Use a Deployment to keep the desired number of app Pods running.

## Notes

- A **Pod** is the smallest unit Kubernetes schedules. Pods can be replaced
  and their IP addresses can change.
- A **Deployment** manages a **ReplicaSet**, which keeps the target number of
  Pods running. Use this for most stateless apps.
- **StatefulSets** give Pods stable identities and storage; **DaemonSets**
  run on selected nodes; **Jobs/CronJobs** run tasks to completion or on a
  schedule.

![Deployment ownership and how a missing Pod is replaced](../images/03-pods-and-workloads.svg)

## Try it

Run from the project root. The ConfigMap is required by this Deployment:

```bash
kubectl apply -f manifests/configmap.yaml
kubectl apply -f manifests/deployment.yaml
kubectl rollout status deployment/web -n k8s-lab
kubectl scale deployment/web --replicas=3 -n k8s-lab
kubectl get pods -n k8s-lab
kubectl scale deployment/web --replicas=2 -n k8s-lab
```

**Check:** If one managed Pod is deleted, what restores the target count?
**The ReplicaSet creates a replacement.**
