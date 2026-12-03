# Visual command guide

This folder is the **command image gallery**. Each diagram shows what a common
`kind` or `kubectl` command asks for, which Kubernetes components are involved,
and what to look for in the result. Open an SVG in a browser to zoom in, or use
the Markdown preview to read the diagrams with their notes.

These are pictures to help explain commands, not a substitute for running them.
Use the course lesson links for full instructions and safe practice steps.

## Create and inspect a cluster

### `kind create cluster`

Creates a local Kubernetes cluster using Docker containers as nodes. The
default cluster has one node that runs the control plane and workloads.
Use `kind get clusters` to list kind clusters and
`kubectl config current-context` to check which cluster kubectl targets.

![kind creates a Kubernetes node container in Docker](kind-cluster.svg)

More: [Kubernetes and kind lesson](../../lessons/00-what-is-kubernetes-and-kind.md)
and [installation guide](../../INSTALL.md).

### `kubectl get nodes`

Asks the API server for Node objects in the current cluster and prints a
summary. `Ready` describes a node condition; it does not prove that every
application Pod is healthy.

![kubectl get nodes request and response](kubectl-get-nodes.svg)

More: [cluster architecture lesson](../../lessons/01-how-a-cluster-works.md).

## Apply and inspect resources

### `kubectl apply -f FILE`

Sends the resource configuration from a local YAML file to the API server.
Controllers then work toward that desired state.

![kubectl apply sends desired configuration to the API server](kubectl-apply.svg)

More: [kubectl, YAML, and desired state lesson](../../lessons/02-kubectl-yaml-and-state.md).

### `kubectl get pods -n k8s-lab`

Lists Pod objects in the selected namespace. The table is a quick snapshot;
use `describe` or `logs` to investigate a problem.

![kubectl get pods lists Pods in one namespace](kubectl-get-pods.svg)

More: [Pods and workloads lesson](../../lessons/03-pods-and-workloads.md).

### `kubectl describe pod NAME -n k8s-lab`

Shows details about a resource and related recent events, which can help
explain scheduling, image-pull, or probe problems.

![kubectl describe returns resource details and events](kubectl-describe.svg)

More: [troubleshooting lesson](../../lessons/09-observability-and-troubleshooting.md).

### `kubectl logs POD -n k8s-lab`

Reads output written by a container to standard output and standard error.
For multi-container Pods, add `-c CONTAINER`; after a restart, try
`--previous`.

![kubectl logs retrieves a container output stream](kubectl-logs.svg)

More: [troubleshooting lesson](../../lessons/09-observability-and-troubleshooting.md).

## Connect and change workloads

### `kubectl port-forward service/web 8080:80 -n k8s-lab`

Temporarily forwards a local port to a Pod selected by the Service. Keep the
command running while using `http://localhost:8080`; this does not expose a
public Service.

![kubectl port-forward creates a temporary local connection](kubectl-port-forward.svg)

More: [networking and Services lesson](../../lessons/05-networking-and-services.md).

### `kubectl scale` and `kubectl rollout status`

Scaling changes the Deployment's desired replica count. The Deployment
controller creates or removes Pods; `rollout status` watches whether the new
version becomes available.

```bash
kubectl scale deployment/web --replicas=3 -n k8s-lab
kubectl rollout status deployment/web -n k8s-lab
```

![kubectl scale changes desired replicas and rollout status watches progress](kubectl-scale-rollout.svg)

More: [workloads lesson](../../lessons/03-pods-and-workloads.md) and
[release lesson](../../lessons/10-releases-and-extensions.md).

### `kubectl delete`

Requests that Kubernetes remove a resource. Deleting a namespace also removes
the namespaced resources inside it, and cleanup can take time.

![kubectl delete requests resource cleanup](kubectl-delete.svg)

More: [cleanup instructions](../../../README.md#clean-up).

## Explore related diagrams

- [Lesson diagrams](../) explain Kubernetes topics such as networking,
  storage, security, and troubleshooting.
- The [online-store tour](../../ONLINE-STORE.md) connects several topics in one
  illustrative story and shows the matching runnable NGINX demo.
- The [course guide](../../README.md) links to every lesson.
- The [certification path diagram](../certification-path.svg) shows how the
  course connects to certification study.
