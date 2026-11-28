# 01 | How a cluster works

**Goal:** Follow a request from `kubectl` to a running Pod.

## Notes

- The **API server** is the cluster's front door. It stores cluster state in
  **etcd**.
- The **scheduler** chooses a node for a new Pod.
- **Controllers** compare desired state with actual state and correct
  differences.
- On each node, the **kubelet** asks the container runtime to run assigned
  Pods.
- This repeating correction is called **reconciliation**.

![Cluster architecture and the path from desired state to a running Pod](../images/01-cluster-architecture.svg)

## Try it

```bash
kubectl get nodes -o wide
kubectl get pods -n kube-system
```

The first command shows cluster nodes; the second shows system components.

**Check:** Which component chooses a node? **The scheduler.** Which component
keeps correcting state? **Controllers.**
