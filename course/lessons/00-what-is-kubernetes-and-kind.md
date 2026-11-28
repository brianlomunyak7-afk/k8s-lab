# 00 | Kubernetes and kind

**Goal:** Know what Kubernetes does and what kind adds.

## Notes

- A **container** runs an application; Kubernetes manages containers across
  machines called **nodes**.
- A **cluster** is the control plane plus its nodes.
- **kind** creates a local Kubernetes cluster using Docker containers as nodes.
- **kubectl** is the command-line client for the Kubernetes API. Kubernetes
  does not build your app image.

![kind and Kubernetes: two diagrams showing the local cluster and its startup flow](../images/00-kind-and-kubernetes.svg)

## Try it

After following the [install guide](../INSTALL.md), check the cluster created
from the root README:

```bash
kind get clusters
kubectl config current-context
kubectl get nodes
```

The context should be `kind-beginner-lab`; the node should show `Ready`.

**Check:** Is kind Kubernetes? **No**—kind creates a local cluster that runs
Kubernetes. Does Kubernetes build your image? **No**—you provide the image.
