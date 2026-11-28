# Kubernetes Lab: Beginner to Certification Prep

**Learn Kubernetes by building. Understand clusters by doing.**

A beginner-friendly, hands-on course for learning Kubernetes on your own
computer. Every lesson includes plain-language notes, a local SVG picture, a
small lab, and a quick knowledge check.

<p align="center">
  <img src="course/images/kubernetes-intro.gif" alt="Animated Kubernetes learning prompts with an API server connected to Pods" width="850">
</p>

## Start in three steps

1. **Install Docker, kubectl, and kind:** follow the
   [step-by-step install guide](course/INSTALL.md).
2. **Create your local cluster** from this project directory:

   ```bash
   kind create cluster --name beginner-lab
   kubectl get nodes
   kubectl apply -f manifests/namespace.yaml
   ```

   The node should show `Ready`.

3. **Start learning:** use the [course guide](course/README.md) to follow the
   lessons in order.

## Course pictures

Diagrams are stored as local SVG image files, so they show in the VS Code
Markdown Preview and on GitHub without a Mermaid extension. In VS Code, open
this file and select **Markdown: Open Preview** (Ctrl+Shift+V).

![Kubernetes certification learning paths](course/images/certification-path.svg)

For diagrams that show what common `kind` and `kubectl` commands interact with,
visit the [visual command guide](course/images/commands/README.md).

## Certification direction

The course builds a foundation for KCNA, CKAD, CKA, KCSA, and CKS study. It is
not a guarantee of exam readiness; use the current official exam objectives
and additional timed practice. See the [certification study path](course/CERTIFICATIONS.md).

## Clean up

When you finish, remove the practice namespace and local cluster:

```bash
kubectl delete namespace k8s-lab
kind delete cluster --name beginner-lab
```

The `manifests/` directory contains the Pod, Deployment, Service, and ConfigMap
used by the lessons. Apply them when a lesson tells you to.

 